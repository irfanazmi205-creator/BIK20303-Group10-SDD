# e-Eats: Campus Food Delivery \& Pre-Order System for 

# UTHM Cafeterias 



### SECTION 2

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

