# e-Eats: Campus Food Delivery \& Pre-Order System for

# UTHM Cafeterias



### SECTION 2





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

