First make sure you have setup credentials for AFD API. You can do that by going to Setup -> Custom Settings -> Click manage next to Address Config.
Then click New default organization level. Then you will need to add Serial, Password and maximum response. Maximum response is how many results you want to show when you searching for address.

After you have setup credentials, you need to make sure that you have updated/imported country list into AFD Countries Object.
![image](https://user-images.githubusercontent.com/66179470/180747048-4dab7702-999f-40af-a8f6-7485ad07123e.png)
[New AFD Countries Report-2022-07-25-11-08-14.xlsx](https://github.com/ZENTSO/ZenFlows-Components/files/9180203/New.AFD.Countries.Report-2022-07-25-11-08-14.xlsx)

1. For required field = Is required? True/False
2. For display label for input field = Label
3. For help text icon with help info = Help text
4. Allow user to override input value from validation = Allow override (True/False)
5. Display Validate button = if this is true validate button will appear and validation will only do when user click on button. If this is false validation will happen on blur event.
6. Custom Error Message for User = if value is in there this value will display as error message if email is not valid.
7. Phone Value = to assign to output variable to use in Flow.
8. Error Code from AFD API= this will return error code and you can assign to variable to use in flow.
9. Error Message from AFD API= this will return error message and you can assign to variable to use in flow.
10. You can set default country for your search component. You can find those country codes in Country List as above.
 
![image](https://user-images.githubusercontent.com/66179470/180751631-982498db-1e4a-47c2-b72a-dd30d16dd379.png)
