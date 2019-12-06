This service has three endpoints to access or change notifications in it's database

* GET: "/"

This request returns all unread notification for a given user in order from latest to oldest. This user will be parsed from the JWT header before reaching the service layer. If there are fewer than 5 unread notifications for a user, read notifications will be added to the list in order of latest to oldest until a combined list of 5 is reached. If there are fewer than 5 total read and unread notifications for a user, all notifications for that user will be returned. 

* GET: "/history?page=n"

This request returns pagenated notifications for a given user in order from latest to oldest on page *n* where each page contains 12 notifications. The user will be parsed from the JWT header of the request before reaching the service layer. If less than 12 notifications are on the given page, all of them will be returned, but none will be added. If no notifications are on the given page, nothing will be returned.

* PATCH: "/"

This request accepts a data transfer object (DTO) containing {notification_id: int, user_id: int}. The request will be validated against the userid parsed from the JWT header. Once the request is validated, the "read" state will be changed from *unread* to *read*. A response code of 1 is returned on a success and a 0 is returned on a failure. 