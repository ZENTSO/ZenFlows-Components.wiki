
First you need to make sure that you have updated/imported country list into AFD Countries Object.
![image](https://user-images.githubusercontent.com/66179470/188901265-90e27f8d-80c0-4aad-b421-9378c9a0562a.png)
![image](https://user-images.githubusercontent.com/66179470/188901352-77ccb0ed-40c3-4b5c-a3a4-d62805d5d1a3.png)


[AFD Countries.xlsx](https://github.com/ZENTSO/ZenFlows-Components/files/9180207/AFD.Countries.xlsx)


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
11. AFD Serial = this is required field and need to supply Serial number given by AFD.
12. AFD Password = this is required field and need to supply Password given by AFD for Serial.

![image](https://user-images.githubusercontent.com/66179470/180751631-982498db-1e4a-47c2-b72a-dd30d16dd379.png)
