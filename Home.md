# Advertiser Endpoints

**POST http://api.audiencelogy.com/adxapiv2/generic**

This creates a new advertiser for your network.

**Parameters**

You should post the properties . For example, the following could be used to create a new advertiser:

        {
	"RequestType": "Registration",
	"Operation": "N",
        "UserName": "",
        "Password": "",
        "CompanyName": "",
        "Name": "",
        "Email": "",
        "Role": "",
        "Address": "",
        "City": "",
        "State": "",
        "Zip": "",
        "Country": "",
        "Phone": "",
        "SendMail": ""
        }


Properties:

**RequestType** - string - Name of the API. **Required.**

**Operation** - string - (Required) - Operation type .

**UserName** - string - (Required) - Name of the new User.

**Password** - string - (Required) - Password of the new User.

**CompanyName** - string - (Required) - CompanyName of the new User.

**Name** - string - (Required) - Name of the new User.

**Email** - string - (Required) - Email ID of the new User.

**Role** - string - (Required) - Role of the new User. Role should be either ADVERTISER or PUBLISHER

**Address** - string - (Optional) - Address of the new User.

**City** - string - (Required) - City of the new User.

**State** - string - (Required) - State of the new User.

**Zip** - string - (Required) - Zip of the new User.

**Country** - string - (Required) - Country of the new User.

**Phone** - string - (Optional) - Phone of the new User.

**SendMail** - string - (Required) - Email Notification Enabled or Disabled. (Y or N).

**JSON Example**

     {
	"RequestType": "Registration",
	"Operation": "N",
	"UserName": "j!123",
	"Password": "3d801aa532c1cec3ee82d87a99fdf63f",
	"CompanyName": "",
	"Name": "John",
	"Email": "John@g.com",
	"Role": "ADVERTISER",
	"Address": "",
	"City": "Mumbai",
	"State": "MH",
	"Zip": "413501",
	"Country": "IN",
	"Phone": "1234567890",
	"SendMail": "Y"
      }


The result will include the unique user ID that can be used to update or remove the user in the future. Here is a sample result:

     {
     "UserCode": "23",
     "Message": [{
     "ReturnCode": 0,
     "ReturnMesg": "Success"
     }]
    }



