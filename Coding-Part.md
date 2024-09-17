#### **API Coding Documentation**

## Donwload database

Download the SQL Server script database for well-using APIs data.

![image](https://github.com/user-attachments/assets/f9c630e3-b166-47bd-bf75-f28362969321)

## Using Postman

In this part I recommend having the Postman collection that it's in the Code - GitHub. And staring debugging how responses the APIs

![image](https://github.com/user-attachments/assets/4076737b-256f-4adc-a12e-d115dd030321)

## How it was the coding solution

It created a 5 services depending each step that the Real State needs.

### create-property

1. Description: This POST service is going to create a property and save the data in the table 'Property'. And the final result show the message that it was created successfully and the body that it was created and related to an owner.

![image](https://github.com/user-attachments/assets/2e756466-5676-4a7a-9c76-c3d57458775f)

###  add-image

1.  Description: This Post service is going to save the images in the table 'PropertyImage' that represents the image property. The final result shows the message that the image was added successfully and which property has the image.

![image](https://github.com/user-attachments/assets/4a502265-a2e9-42f3-8d5f-00d6d3f4f0d4)

### change-price

1. Description: This PUT service is going to change the price of the property and saving the result in the table 'Property'. The final result shows the massage that the price of the property it was change successfully. And show the list of the property.

![image](https://github.com/user-attachments/assets/87588ed3-9723-497b-beb2-bd6aafbc06d8)

### update-property

1. Description: This PUT service update the information of a property, and save the information in the table 'Property'. The result shows the massage that it was chage successfully adn show the list of the property.

![image](https://github.com/user-attachments/assets/2299090c-17d0-49a8-b025-78e34f82a3c3)

### list-properties

1. Description: This GET service obtains all the list properties by using Name, Price or CodeInternal. And the massage shows all the properties related by one those variables we use.

![image](https://github.com/user-attachments/assets/13890da0-95ee-4c5f-8a3a-3a02dbc6d53d)





