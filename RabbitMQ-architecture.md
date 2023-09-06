We decided to use this architecture since UpdateArticles service needs to know which operation it should replicate in the search database, such as create/update/delete operations when it receives a message from ArticlesAPI. Also, ArticlesAPI needs to send some messages (create and update) to the notification service.
The solution was to use a topic exchange that directs the message from ArticlesAPI to the correspondent operation queue (three for updateArticlesService and one for notificationService).

![image](https://github.com/AlexisCesar/TheWriteCorner/assets/42656077/2a42852f-086f-4629-99ce-29fc58d11dc3)
