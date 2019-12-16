# Technologies
We use Junit and Mockito to test our controller and service layer implementing every possible scenarios.

## Controller Test
These are the test cases for the controller test

1. public void updateReadHappyPath() throws Exception
2. public void updateReadNotFound() throws Exception
3. public void updateReadPermissionDenied() throws Exception 
4. public void updateUnreadHappyPath() throws Exception 
5. public void updateUnreadNotFound() throws Exception
6. public void updateUnreadPermissionDenied() throws Exception

## Service Test
These are the test cases for the service test

1. public void readHappyPath() throws Exception
2. public void readNotFoundPath() throws Exception
3. public void readFirstForbiddenPath() throws Exception
4. public void readSecondForbiddenPath() throws Exception
5. public void unreadHappyPath() throws Exception
6. public void unreadNotFoundPath() throws Exception
7. public void unreadFirstForbiddenPath() throws Exception
8. public void unreadSecondForbiddenPath() throws Exception
9. public void getAllIsReadFalse()
10. public void getAllIsReadTrue()
11. public void getFourTrueAndOneFalse()
12. public void getThreeTrueAndTwoFalse()
13. public void getTwoTrueAndThreeFalse()
14. public void getOneTrueAndFourFalse()
15. public void testPaginationFullPage()