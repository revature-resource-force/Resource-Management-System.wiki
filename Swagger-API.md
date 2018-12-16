Swagger : 
The following is the .yml file that can be used for Swagger documentations. It's posted here in case we are unable to host it on the S3. This document is missing specifications for the USERS endpoints (Slack API).

`swagger: '2.0'
info:
  description:
    This is Revature's Resource Reservation system. Associates and employees are able to reserve resources such as offices, rooms, and cubicles for various business needs.
  version: 1.0.0
  title: Resource Reservation System
  termsOfService: ???
  contact:
    email: hr@revature.com
# host: ??? resources.revature.com 
# basePath: /  # NOTE: /v2 could go here later on
tags:
- name: resources
  description: CRUD operations about Resources.
- name: reservations
  description: CRUD Operations about Reservations and resources as they pertain to existing reservations.
# schemes:
# - http
paths:
  /resources:
    post:
      tags: 
      - resources
      summary: Creates new resource.
      description: All fields are required except ID. Successful requests will recieve a response of resource object with it's ID from the database.
      operationId: createResource
      consumes:
      - application/json
      produces:
      - application/json
      parameters:
      - in: body
        name: body
        description: new resource to be added (id not required)
        required: true
        schema:
          $ref: '#/definitions/Resource'
      responses:
        200:
          description: Successful operation
          schema:
            $ref: '#/definitions/Resource'
        400:
          description: Invalid resource
        401:
          description: Permission denied
    put:
      tags: 
      - resources
      summary: Updates existing resource.
      description: All fields are required except ID. Sucsessful requests will recieve a response of modified resource object.
      operationId: updateResource
      consumes:
      - application/json
      produces:
      - application/json
      parameters:
      - in: body
        name: body
        description: new resource to be updated
        required: true
        schema:
          $ref: '#/definitions/Resource'
      responses:
        200:
          description: successful operation
          schema:
            $ref: '#/definitions/Resource'
        400:
          description: Invalid resource
        401:
          description: Permission denied
        404:
          description: Resource does not exist
    get:
      tags: 
      - resources
      summary: Get all resources by campus or building
      description: Retrieve list of resources from the database.
      operationId: getResources
      parameters:
      - name: campusId
        in: query
        description: IDs of campus from which to get resources
        required: true
        type: integer
      produces:
      - application/json
      responses:
        200:
          description: Successful operation
          schema:
            type: array
            items:
              $ref: '#/definitions/Resource'
        401:
          description: Unauthorized request
  /resources/{idArray}:
    get:
      tags:
      - resources
      summary: Get resources by IDs, used by Reservatino service to fill in information for a user's list of reservations.
      description: For valid response, resource IDs must refer to existing resources.
      operationId: getResource
      produces:
      - application/json
      parameters:
      - name: idArray
        in: path
        description: IDs of resource to be fetched
        required: true
        type: array
        items: 
          type: integer
        format: int64
      responses:
        200:
          description: Successful operation
          schema:
            type: array
            items:
              $ref: '#/definitions/Resource'
        400:
          description: Invaid ID supplied
        401:
          description: Unauthorized request
        403:
          description: No results found
  /resources/campuses:
    get:
      tags: 
      - resources
      summary: Get all campuses where resources are located
      description: Retrieve list of campuses from the database.
      operationId: getCampuses
      produces:
      - application/json
      responses:
        200:
          description: Successful operation
          schema:
            type: array
            items:
              $ref: '#/definitions/Campus'
        401:
          description: Unauthorized request
    post:
      tags: 
      - resources
      summary: Add new campus
      description: Create a new campus
      operationId: createCampus
      produces:
      - application/json
      parameters:
      - name: id
        in: query
        required: false
        type: integer
      responses:
        200:
          description: Successful operation
          schema:
            type: array
            items:
              $ref: '#/definitions/Campus'
        401:
          description: Unauthorized request
  /resources/buildings/{id}:
    get:
      tags: 
      - resources
      summary: Get all resources in a building
      description: Returns list of campuses from the database.
      operationId: resourcesByBuilding
      produces:
      - application/json
      parameters:
      - name: id
        required: true
        in: path
        type: integer
      responses:
        200:
          description: Successful operation
          schema:
            type: array
            items:
              $ref: '#/definitions/Building'
        401:
          description: Unauthorized request
  /resources/buildings:
    post:
      tags: 
      - resources
      summary: Create new building in which resources may be located
      description: Returns building with ID from the database
      operationId: createBuilding
      produces:
      - application/json
      parameters:
      - name: building
        in: body
        required: true
        schema:
          $ref: '#/definitions/Building'
      responses:
        200:
          description: Successful operation
          schema:
            type: array
            items:
              $ref: '#/definitions/Building'
        401:
          description: Unauthorized request

  /reservations:
    post:
      tags:
      - reservations
      summary: Create new reservation
      description: Returns new reservation with id stored in database
      operationId: createReservation
      produces:
      - application/json
      parameters:
      - name: reservation
        in: body
        required: true
        schema:
          $ref: '#/definitions/Reservation'
      responses:
        200:
          description: Successful operation
          schema:
            type: array
            items:
              $ref: '#/definitions/Reservation'
        401:
          description: Authentication required
        400:
          description: Invalid request
    put:
      tags:
      - reservations
      summary: Update existing reservation
      description: Updates reservation. Cancelled reservations cannot be updated.
      operationId: updateReservation
      produces:
      - application/json
      parameters:
      - name: reservation
        in: body
        required: true
        schema:
          $ref: '#/definitions/Reservation'
      responses:
        200:
          description: successful operation
          schema:
            type: array
            items:
              $ref: '#/definitions/Reservation'
        401:
          description: Authentication required
        400:
          description: Invalid request
  /reservations/{id}:
    get:
      tags:
      - reservations
      summary: Get existing reservation by ID
      description: Reservation ID must exist for valid response
      operationId: getReservation
      produces:
      - application/json
      parameters:
      - name: id
        in: path
        required: true
        type: integer
      responses:
        200:
          description: successful operation
          schema:
            type: array
            items:
              $ref: '#/definitions/Reservation'
        401:
          description: Authentication required
        400:
          description: Invalid request
  /reservations/available:
    get:
      tags:
      - resources
      - reservations
      summary: Get resources availabe during a time frame at a location; gets resources open for a new reservation.
      description: Either building or campus is required for valid response
      operationId: getAvailableResources
      produces:
      - application/json
      parameters:
      - name: startTime
        in: query
        required: true
        type: string
        format: date-time
      - name: endTime
        in: query
        required: true
        type: string
        format: date-time
      - name: campusId
        in: query
        required: false
        type: integer
      - name: buildingId
        in: query
        required: false
        type: integer
      responses:
        200:
          description: successful operation
          schema:
            type: array
            items:
              $ref: '#/definitions/Reservation'
        401:
          description: Authentication required
        400:
          description: Invalid request

  /reservations/cancel:
    put:
      tags:
      - reservations
      summary: Cancel existing reservation
      description: Reservation must exist and the user must have permission to cancel the reservation.
      operationId: cancelReservation
      produces:
      - application/json
      parameters:
      - name: id
        type: integer
        in: query
        required: true
      responses:
        401:
          description: Authentication required
        404:
          description: Reservation not found
  /reservations/users:
    get:
      tags:
      - reservations
      summary: Get reservations by user ID
      description: User must exist and be the one logged in to get valid response. If upcoming boolean is false or null, return all. 
      operationId: getReservationsByUser
      produces:
      - applicaiton/json
      parameters:
      - name: userId
        in: query
        type: integer
        required: true
      - name: upcoming
        in: query
        type: boolean
        required: false
      responses:
        200:
          description: Successful operation
        400:
          description: Invalid input
        401:
          description: Authentication required
  /reservations/authentication:
    get:
      tags:
      - reservations
      summary: Get user authentication from slack code.
      description: Slack code is sent to the server, server contacts slack and returns user's information. 
      operationId: authenticateUser
      produces:
      - applicaiton/json
      parameters:
      - name: code
        in: query
        type: string
        required: true
      responses:
        200:
          description: Successful operation
        400:
          description: Invalid input
definitions:
  Reservation:
    type: object
    required: 
    - id
    properties:
      id:
        type: integer
      purpose:
        type: string
        enum:
        - interview
        - panel
      startTime:
        type: string
        format: date-time
      endTime:
        type: string
        format: date-time
      resource:
        type: integer
      userEmail:
        type: string
      cancelled:
        type: boolean
      approved:
        type: boolean
  Resource:
    type: object
    required:
    - name
    - type
    - buldingId
    - enabled
    - retired
    - availableStartDate
    - reservableAfter
    - reservabbleAbfore
    - availableDays
    - hasEthernet
    - hasComputer
    - numberOfOutlets
    - hasMicrophone
    properties:
      id:
        type: integer
        example: 1235435
      name:
        type: string
        example: Room 113 Cube A
      buildingId:
        type: integer
        example: 1
      type:
        type: string
        enum:
        - cubicle
        - office
      enabled:
        type: boolean
      retired:
        type: boolean
      availableStartDate:
        type: string
        format: date
        example: 2018-03-04T
      reservableAfter:
        type: string
        format: time
        example: 9:12:33.001
      reservableBefore:
        type: string
        format: time
        example: 9:12:33.001
      availableDays:
        type: string
        enum: [Sunday, Monday, Tuesday, Wednesday, Thursday, Friday, Saturday]
        example: Monday,Tuesday,Wednesday,Thursday,Friday
      hasEthernet:
        type: boolean
        example: true
      hasComputer:
        type: boolean
        example: false
      numberOfOutlets:
        type: integer
        example: 4
      hasMicrophone:
        type: boolean
        example: true
  Campus:
    type: object
    properties:
      id: 
        type: integer
      name:
        type: string
      state:
        type: string
      buildings:
        type: array
        items:
          $ref: '#/definitions/Building'
  Building:
    type: object
    properties:
      id:
        type: integer
      name:
        type: string
      campusId:
        type: integer
        
# Added by API Auto Mocking Plugin
######## To be updated:
host: resourcereservations.revature.com
basePath: /Reservations/1.0.0
schemes:
 - https`
