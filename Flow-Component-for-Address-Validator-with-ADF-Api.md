First make sure you have setup credentials for AFD API. You can do that by going to Setup -> Custom Settings -> Click manage next to Address Config.
Then click New default organization level. Then you will need to add Serial, Password and maximum response. Maximum response is how many results you want to show when you searching for address.

After you have setup credentials, you need to make sure that you have updated/imported country list into AFD Countries Object.
![image](https://user-images.githubusercontent.com/66179470/180747048-4dab7702-999f-40af-a8f6-7485ad07123e.png)
[AFD Countries.xlsx](https://github.com/ZENTSO/ZenFlows-Components/files/9180209/AFD.Countries.xlsx)



1. You can set default country for your search component. You can find those country codes in Country List as above.
![image](https://user-images.githubusercontent.com/66179470/180746717-1f2d8b49-140a-4a36-98b6-d0bab6ee3a1d.png)

2. Need to setup AFD Serial and Password for component. You can also set address field type, valid values are International or Standard.
![image](https://user-images.githubusercontent.com/66179470/189666958-28c48900-2dbe-4b78-b6bb-8e8e2cccea8c.png)

3. need to set the values to display on screen. You can set these in AFD Field to map for Output Line 1 to 10.
![image](https://user-images.githubusercontent.com/66179470/180744947-66bb2aa4-6a59-4328-b44c-d164be63e380.png)

4. If user need to combined street outputvalues please make sure you set true in following properties
![image](https://user-images.githubusercontent.com/66179470/191073781-636f58c3-990c-43e4-9c63-3265b1f32361.png)

5. If user want to make how many columns display on screen please set in following property:
![image](https://user-images.githubusercontent.com/66179470/191073920-14bd2e96-2fe3-4f0f-bbf9-e9d8c548f566.png)


Sample result and fields from AFD Response for International Field Type
            "@value": "1",
            "Postcode": "11219-5395",
            "PostcodeFrom": "",
            "Key": "004814709462150",
            "List": "11219-5395     Manhatten Incense Works, 6215 14th Ave, Brooklyn, NY",
            "CountryISO": "USA",
            "Address1": "Manhatten Incense Works",
            "Address2": "6215 14th Ave",
            "Address3": "Brooklyn NY 11219-5395",
            "Address4": "",
            "Address5": "",
            "Address6": "",
            "Address7": "",
            "OrganisationName": "Manhatten Incense Works",
            "Department": "",
            "SubBuilding": "",
            "Building": "",
            "Number": "6215",
            "DependentThoroughfare": "",
            "Thoroughfare": "14th Ave",
            "Locality": "",
            "Town": "Brooklyn",
            "Principality": "",
            "Region": "NY",
            "Cedex": "",
            "Product": "AFD ZipAddress",
            "Country": "United States of America"

So example of data you want to display and store in your system.
AFD Field to map for Output Line 1 = OrganisationName
AFD Field to map for Output Line 2 = Address1
AFD Field to map for Output Line 3 = Address2
AFD Field to map for Output Line 4 = Town
AFD Field to map for Output Line 5 = Region
AFD Field to map for Output Line 6 = Postcode

You can map as much as up to 10 fields.

4. You can also set Labels for input fields on screen as below:
![image](https://user-images.githubusercontent.com/66179470/180747269-d02105ea-4e08-4a4a-a425-b27f9261b5e3.png)

5. Then you can set selected address values to use in Flow for CRUD. You can set as below:
![image](https://user-images.githubusercontent.com/66179470/180747447-78674cfe-442c-4021-a444-c7ed230b8fba.png)

6. If you want to return crown dependant countries like Isle of Man, Jersey and Guernsey to not return the United Kingdom as the country but instead the Island. Please select true for Crown Country Enabled.
![image](https://user-images.githubusercontent.com/66179470/216651447-d150eb7e-6d46-4cec-9ccf-16140ed60e75.png)

All API Calls will be stored in object name called AFD API Logs:
![image](https://user-images.githubusercontent.com/66179470/180751147-7a6c8d59-05d5-4907-ac7e-6cfd4c400c70.png)

 