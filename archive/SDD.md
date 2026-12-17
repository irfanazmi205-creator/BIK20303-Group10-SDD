# e-Eats: Campus Food Delivery \& Pre-Order System for 

# UTHM Cafeterias 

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


### SECTION 2

