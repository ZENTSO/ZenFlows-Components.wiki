First make sure you have setup credentials for AFD API. You can do that by going to Setup -> Custom Settings -> Click manage next to Address Config.
Then click New default organization level. Then you will need to add Serial and Password.

![image](https://user-images.githubusercontent.com/66179470/180750423-df7bbb72-77df-414a-abfc-f2484e3893f9.png)

1. For required field = Is required? True/False
2. For display label for input field = Label
3. For help text icon with help info = Help text
4. Allow user to override input value from validation = Allow override (True/False)
5. Display Validate button = if this is true validate button will appear and validation will only do when user click on button. If this is false validation will happen on blur event.
6. Custom Error Message for User = if value is in there this value will display as error message if email is not valid.
7. Email Value = to assign to output variable to use in Flow.
8. Error Code = this will return error code and you can assign to variable to use in flow.
9. Error Message = this will return error message and you can assign to variable to use in flow.

All API Calls will be stored in object name called AFD API Logs:
![image](https://user-images.githubusercontent.com/66179470/180751147-7a6c8d59-05d5-4907-ac7e-6cfd4c400c70.png)
