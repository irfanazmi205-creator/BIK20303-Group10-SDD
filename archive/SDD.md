irfan-pdl
# e-Eats: Campus Food Delivery \& Pre-Order System for

# UTHM Cafeterias
=======
# e-Eats: Campus Food Delivery \& Pre-Order System for Orders
# UTHM Cafeterias 
### SECTION 2
main

suno-pickup-slots-pdl
FUNCTION recommendSlots(orderId) RETURNS list OF SlotOption
  order <- FIND Order WHERE orderID = orderId
  IF order IS NULL THEN
    RAISE ERROR("ORDER_NOT_FOUND")
  END IF

  workload <- CALL KitchenQueue.getWorkload(order.vendorID)
  orderPrep <- 0
  FOR EACH item IN FIND ALL OrderItem WHERE orderID = orderId
    menuItem <- FIND MenuItem WHERE itemID = item.itemID
    IF menuItem IS NULL THEN
      RAISE ERROR("MENU_ITEM_NOT_FOUND")
    END IF
    orderPrep <- orderPrep + (menuItem.prepTime * item.quantity)
  END FOR

  earliestReady <- NOW() + workload.backlogMinutes + orderPrep
  slots <- FIND ALL PickupSlot WHERE vendorID = order.vendorID AND endTime > earliestReady

  availableSlots <- empty list
  fullSlots <- empty list

  FOR EACH slot IN slots
    remaining <- slot.capacity - slot.bookedCount
    IF CALL slot.hasCapacity() THEN
      ADD SlotOption(slot, remaining, workload.backlogMinutes, false, false) TO availableSlots
    ELSE
      waitingCount <- COUNT(WaitlistEntry WHERE slotID = slot.slotID AND status = WAITING)
      ADD SlotOption(slot, 0, workload.backlogMinutes, false, true) TO fullSlots
    END IF
  END FOR

  SORT availableSlots BY slot.startTime ASC
  SORT fullSlots BY slot.startTime ASC

  IF COUNT(availableSlots) > 0 THEN
    availableSlots[0].isRecommended <- true
  END IF

  combined <- availableSlots + fullSlots
  RETURN FIRST MAX_SLOT_OPTIONS OF combined
END FUNCTION

FUNCTION joinWaitlist(orderId, slotId) RETURNS WaitlistEntry
  order <- FIND Order WHERE orderID = orderId
  slot <- FIND PickupSlot WHERE slotID = slotId
  IF order IS NULL OR slot IS NULL THEN
    RAISE ERROR("NOT_FOUND")
  END IF
  IF order.status NOT IN {CONFIRMED, PAID} THEN
    RAISE ERROR("INVALID_ORDER_STATE")
  END IF
  IF EXISTS WaitlistEntry WHERE orderID = orderId AND status = WAITING THEN
    RAISE ERROR("ALREADY_ON_WAITLIST")
  END IF

  IF CALL slot.hasCapacity() THEN
    CALL slot.book(orderId)
    CALL Order.updateStatus(orderId, CONFIRMED)
    CALL KitchenQueue.addOrder(orderId)
    RETURN NULL
  END IF

  position <- COUNT(WaitlistEntry WHERE slotID = slotId AND status = WAITING) + 1
  entry <- CREATE WaitlistEntry(order.studentID, orderId, slotId, position, WAITING, NOW())
  CALL NotificationService.send(order.studentID, WAITLIST, "You are #" + position + " on the waitlist.")
  RETURN entry
END FUNCTION

PROCEDURE promoteNext(slotId)
  slot <- FIND PickupSlot WHERE slotID = slotId
  IF slot IS NULL THEN
    RAISE ERROR("SLOT_NOT_FOUND")
  END IF

  IF NOT CALL slot.hasCapacity() THEN
    RETURN
  END IF

  nextEntry <- FIND FIRST WaitlistEntry WHERE slotID = slotId AND status = WAITING ORDER BY position ASC
  IF nextEntry IS NULL THEN
    RETURN
  END IF

  booked <- CALL slot.book(nextEntry.orderID)
  IF booked THEN
    CALL nextEntry.promote()
    CALL Order.updateStatus(nextEntry.orderID, CONFIRMED)
    CALL KitchenQueue.addOrder(nextEntry.orderID)
    CALL NotificationService.send(nextEntry.studentID, WAITLIST, "A slot opened up for your order.")
  END IF
END PROCEDURE

OrderService.placeOrder(studentId, items, mode, slotId?, location?)
 main

FUNCTION placeOrder(studentId, items, mode, slotId?, location?) RETURNS Order | ERROR
  // 1. Validate the request
  IF items is empty THEN RETURN ERROR("EMPTY_CART")
  IF mode = DELIVERY AND location is empty THEN RETURN ERROR("LOCATION_REQUIRED")
  student <- FIND Student WHERE studentID = studentId
  IF student not found THEN RETURN ERROR("STUDENT_NOT_FOUND")

  // 2. Validate every item (availability, quantity, one vendor per order)
  vendorId <- FIND MenuItem WHERE itemID = items[0].itemId  ->  vendorID
  FOR EACH line IN items
    menuItem <- FIND MenuItem WHERE itemID = line.itemId
    IF menuItem not found OR menuItem.vendorID <> vendorId THEN RETURN ERROR("INVALID_ITEM")
    IF menuItem.isAvailability = false THEN RETURN ERROR("ITEM_UNAVAILABLE")
    IF line.quantity < 1 THEN RETURN ERROR("INVALID_QUANTITY")
  END FOR

  // 3. Create the order and calculate the total
  order <- CREATE Order(studentId, vendorId, mode, createdAt = now, totalAmount = 0, status = PENDING)
  FOR EACH line IN items
    CREATE OrderItem(order.orderID, line.itemId, line.quantity, line.customization)
  END FOR
  order.totalAmount <- CALL order.calculateTotal(order.orderID)
  IF mode = DELIVERY THEN order.totalAmount <- order.totalAmount + DELIVERY_FEE
  SAVE order

  // 4. Pickup only: reserve a slot BEFORE payment so it cannot be oversold
  slotHeld <- false
  IF mode = PICKUP THEN
    IF slotId is empty THEN
      recommended <- CALL PickupScheduler.recommendSlots(order.orderID)
      IF recommended is empty THEN
        CALL cancelOrder(order.orderID)
        RETURN ERROR("NO_SLOT_AVAILABLE")
      END IF
      slotId <- recommended[0].slotID
    END IF
    slot <- FIND PickupSlot WHERE slotID = slotId
    order.slotID <- slotId;  SAVE order
    TRANSACTION
      IF CALL slot.hasCapacity() THEN
        CALL slot.book(order.orderID)
        slotHeld <- true
      END IF
    END TRANSACTION
  END IF

  // 5. Payment
  method <- payment method chosen at checkout
  result <- CALL PaymentService.authorize(order.orderID, method)
  IF result = FAILURE THEN
    IF slotHeld THEN CALL slot.release(order.orderID)
    CALL order.updateStatus(order.orderID, CANCELLED)
    CALL NotificationService.send(studentId, PAYMENT, "Payment failed. Please retry.")
    RETURN ERROR("PAYMENT_FAILED")
  END IF
  CALL order.updateStatus(order.orderID, CONFIRMED)
  CALL NotificationService.send(studentId, PAYMENT, "Payment received.")

  // 6a. Pickup: kitchen queue, or waitlist when the slot was full
  IF mode = PICKUP THEN
    IF slotHeld THEN
      CALL KitchenQueue.addOrder(order.orderID)
    ELSE
      CALL PickupScheduler.joinWaitlist(order.orderID, slotId)
      CALL order.updateStatus(order.orderID, WAITLISTED)
      CALL NotificationService.send(studentId, WAITLIST, "Slot is full. You are on the waitlist.")
    END IF
    RETURN order
  END IF

  // 6b. Delivery: kitchen queue, then find a runner (retry before giving up)
  CALL KitchenQueue.addOrder(order.orderID)
  request <- CREATE DeliveryRequest(order.orderID, destination = location, status = PENDING, assignedAt = now)
  attempts <- 0;  assigned <- false
  WHILE attempts < MAX_ASSIGN_RETRIES AND assigned = false
    assigned <- CALL RunnerDispatcher.assignRunner(request.requestID)
    attempts <- attempts + 1
  END WHILE
  IF assigned = false THEN
    CALL cancelOrder(order.orderID)            // also refunds the payment
    RETURN ERROR("NO_RUNNER_AVAILABLE")
  END IF
  RETURN order
END FUNCTION

OrderService.cancelOrder(orderId)

FUNCTION cancelOrder(orderId) RETURNS boolean | ERROR
  order <- FIND Order WHERE orderID = orderId
  IF order not found THEN RETURN ERROR("ORDER_NOT_FOUND")
  IF order.status NOT IN {PENDING, WAITLISTED, CONFIRMED} THEN
    RETURN ERROR("NOT_CANCELLABLE")            // already preparing, out for delivery or done
  END IF

  CALL order.cancel(orderId)

  // Release pickup resources
  IF order.slotID is not empty THEN
    slot <- FIND PickupSlot WHERE slotID = order.slotID
    entry <- FIND WaitlistEntry WHERE orderID = orderId AND status = WAITING
    IF entry found THEN
      CALL entry.expire()                       // never held a seat
    ELSE
      CALL slot.release(orderId)
      CALL PickupScheduler.promoteNext(slot.slotID)
    END IF
  END IF

  // Release delivery resources
  request <- FIND DeliveryRequest WHERE orderID = orderId
  IF request found THEN
    CALL request.updateStatus(FAILED)
    IF request.runnerID is not empty THEN
      runner <- FIND Runner WHERE runnerID = request.runnerID
      runner.activeDeliveries <- MAX(0, runner.activeDeliveries - 1)
      IF runner.activeDeliveries = 0 THEN runner.isAvailability <- true
      SAVE runner
    END IF
  END IF

  // Refund only if money was taken
  payment <- FIND Payment WHERE orderID = orderId
  IF payment found AND payment.status = PAID THEN CALL PaymentService.refund(orderId)

  CALL NotificationService.send(order.studentID, PREPARATION, "Your order was cancelled.")
  RETURN true
END FUNCTION

OrderService.confirmDelivery(requestId, proofPhoto)

FUNCTION confirmDelivery(requestId, proofPhoto) RETURNS boolean | ERROR
  request <- FIND DeliveryRequest WHERE requestID = requestId
  IF request not found THEN RETURN ERROR("REQUEST_NOT_FOUND")
  IF request.status NOT IN {ASSIGNED, PICKED_UP} THEN RETURN ERROR("INVALID_STATE")
  IF proofPhoto is empty THEN RETURN ERROR("PHOTO_REQUIRED")

  CALL request.updateStatus(DELIVERED)
  order <- FIND Order WHERE orderID = request.orderID
  CALL order.updateStatus(order.orderID, COMPLETED)

  runner <- FIND Runner WHERE runnerID = request.runnerID
  runner.activeDeliveries <- MAX(0, runner.activeDeliveries - 1)
  IF runner.activeDeliveries = 0 THEN runner.isAvailability <- true
  SAVE runner

  CALL NotificationService.send(order.studentID, DELIVERY, "Your order has been delivered. Please rate it.")
  RETURN true
END FUNCTION

RunnerDispatcher.assignRunner(requestId)

FUNCTION assignRunner(requestId) RETURNS boolean | ERROR
  request <- FIND DeliveryRequest WHERE requestID = requestId
  IF request not found THEN RETURN ERROR("REQUEST_NOT_FOUND")
  IF request.status <> PENDING THEN RETURN ERROR("INVALID_STATE")

  order <- FIND Order WHERE orderID = request.orderID
  vendor <- FIND Vendor WHERE vendorID = order.vendorID
  vendorPos <- CampusMap.locate(vendor.cafeteria)

  candidates <- FIND ALL Runner WHERE isAvailability = true AND activeDeliveries < MAX_ACTIVE_DELIVERIES
  IF candidates is empty THEN RETURN false

  best <- null
  FOR EACH r IN candidates
    r.dist <- distanceKm(r.currentLat, r.currentLng, vendorPos.lat, vendorPos.lng)
    IF best is null OR r.dist < best.dist
       OR (r.dist = best.dist AND r.activeDeliveries < best.activeDeliveries) THEN
      best <- r
    END IF
  END FOR

  TRANSACTION
    best <- FIND Runner WHERE runnerID = best.runnerID
    IF best.isAvailability = false THEN RETURN false     // taken by a parallel request: caller retries
    CALL request.assignRunner(best.runnerID)
    best.isAvailability <- false                         // reserved until accepted or released
    SAVE best
  END TRANSACTION

  CALL NotificationService.send(best.runnerID, DELIVERY, "New delivery job to " + request.destination)
  RETURN true
END FUNCTION

TrackingService.updateLocation(runnerId, lat, lng) 

FUNCTION updateLocation(runnerId, lat, lng) RETURNS ETA | null | ERROR
  runner <- FIND Runner WHERE runnerID = runnerId
  IF runner not found THEN RETURN ERROR("RUNNER_NOT_FOUND")
  CALL runner.updateLocation(lat, lng)

  request <- FIND DeliveryRequest WHERE runnerID = runnerId AND status IN {ASSIGNED, PICKED_UP}
  IF request not found THEN RETURN null
  RETURN CALL getETA(request.requestID)
END FUNCTION

TrackingService.getETA(requestId)

FUNCTION getETA(requestId) RETURNS DateTime | ERROR
  request <- FIND DeliveryRequest WHERE requestID = requestId
  IF request not found THEN RETURN ERROR("REQUEST_NOT_FOUND")
  IF request.runnerID is empty THEN RETURN ERROR("NO_RUNNER_YET")
  IF request.status IN {DELIVERED, FAILED} THEN RETURN ERROR("DELIVERY_FINISHED")

  runner <- FIND Runner WHERE runnerID = request.runnerID
  dest <- CampusMap.locate(request.destination)

  IF request.status = PICKED_UP THEN
    km <- distanceKm(runner.currentLat, runner.currentLng, dest.lat, dest.lng)
  ELSE                                             // ASSIGNED: runner still has to collect the food
    order <- FIND Order WHERE orderID = request.orderID
    vendorPos <- CampusMap.locate((FIND Vendor WHERE vendorID = order.vendorID).cafeteria)
    km <- distanceKm(runner.currentLat, runner.currentLng, vendorPos.lat, vendorPos.lng)
         + distanceKm(vendorPos.lat, vendorPos.lng, dest.lat, dest.lng)
  END IF

  minutes <- CEILING(km * ROUTE_FACTOR / AVG_SPEED_KMH * 60)
  RETURN now + minutes
END FUNCTION

FUNCTION distanceKm(lat1, lng1, lat2, lng2) RETURNS Decimal      // helper: straight-line (haversine) distance
  a <- SIN((lat2-lat1)/2)^2 + COS(lat1) * COS(lat2) * SIN((lng2-lng1)/2)^2     // angles in radians
  RETURN 2 * 6371 * ARCSIN(SQRT(a))
END FUNCTION





PaymentService.authorize(orderId, method)





FUNCTION authorize(orderId, method) RETURNS SUCCESS | FAILURE

&#x20; order <- FIND Order WHERE orderID = orderId

&#x20; IF order not found THEN RETURN FAILURE

&#x20; payment <- CREATE Payment(orderId, method, amount = order.totalAmount, status = PENDING)



&#x20; IF method = CAMPUS\_CREDIT THEN

&#x20;   TRANSACTION

&#x20;     student <- FIND Student WHERE studentID = order.studentID

&#x20;     IF student.campusCredit < payment.amount THEN

&#x20;       payment.status <- FAILED;  SAVE payment

&#x20;       RETURN FAILURE

&#x20;     END IF

&#x20;     student.campusCredit <- student.campusCredit - payment.amount

&#x20;     SAVE student

&#x20;   END TRANSACTION

&#x20; ELSE                                           // FPX or other online gateway

&#x20;   CALL PaymentGateway.charge(payment.amount, payment.paymentID)

&#x20; END IF



&#x20; paid <- CALL payment.authorize(payment.paymentID)   // verifies and records the outcome

&#x20; IF paid = true THEN RETURN SUCCESS ELSE RETURN FAILURE

END FUNCTION



PaymentService.refund(orderId)

FUNCTION refund(orderId) RETURNS boolean | ERROR

&#x20; payment <- FIND Payment WHERE orderID = orderId

&#x20; IF payment not found OR payment.status <> PAID THEN

&#x20;   RETURN ERROR("NOTHING\_TO\_REFUND")            // also blocks a double refund

&#x20; END IF



&#x20; TRANSACTION

&#x20;   IF payment.method = CAMPUS\_CREDIT THEN

&#x20;     student <- FIND Student for the order

&#x20;     student.campusCredit <- student.campusCredit + payment.amount

&#x20;     SAVE student

&#x20;   ELSE

&#x20;     ok <- CALL PaymentGateway.refund(payment.paymentID, payment.amount)

&#x20;     IF ok = false THEN RETURN ERROR("GATEWAY\_REFUND\_FAILED")

&#x20;   END IF

&#x20;   CALL payment.refund(payment.paymentID, REFUNDED)

&#x20; END TRANSACTION



&#x20; CALL NotificationService.send(student.studentID, PAYMENT, "Your refund has been issued.")

&#x20; RETURN true

END FUNCTION





NotificationService.send(userId, type, message)

FUNCTION send(userId, type, message) RETURNS notificationID | ERROR

&#x20; user <- FIND User WHERE userID = userId

&#x20; IF user not found THEN RETURN ERROR("USER\_NOT\_FOUND")

&#x20; IF message is empty THEN RETURN ERROR("EMPTY\_MESSAGE")



&#x20; n <- CREATE Notification(userId, message, type, sendAt = now, isRead = false)

&#x20; delivered <- CALL PushService.deliver(userId, type, message)

&#x20; // A failed push is not an error: the record above still shows in the in-app list

&#x20; RETURN n.notificationID

END FUNCTION

AnalyticsService.getDailySummary(vendorId, date)

Returns revenue, order count, top sellers, peak hours and average rating for one vendor and one day.

FUNCTION getDailySummary(vendorId, date) RETURNS Summary

&#x20; orders <- FIND ALL Order WHERE vendorID = vendorId AND DATE(createdAt) = date AND status = COMPLETED



&#x20; revenue <- 0;  hourCount\[0..23] <- 0;  itemQty <- empty map

&#x20; FOR EACH order IN orders

&#x20;   revenue <- revenue + order.totalAmount

&#x20;   hourCount\[HOUR(order.createdAt)] <- hourCount\[HOUR(order.createdAt)] + 1

&#x20;   FOR EACH oi IN FIND ALL OrderItem WHERE orderID = order.orderID

&#x20;     itemQty\[oi.itemID] <- itemQty\[oi.itemID] + oi.quantity

&#x20;   END FOR

&#x20; END FOR



&#x20; topSellers <- itemQty sorted by quantity DESC, first 5 entries, each with the MenuItem name

&#x20; maxCount <- MAX(hourCount)

&#x20; peakHours <- all hours h WHERE hourCount\[h] = maxCount AND maxCount > 0

&#x20; avgRating <- AVERAGE(rating) of FIND ALL Feedback WHERE vendorID = vendorId AND DATE(createdAt) = date



&#x20; RETURN Summary(revenue, COUNT(orders), topSellers, peakHours, avgRating)

END FUNCTION

