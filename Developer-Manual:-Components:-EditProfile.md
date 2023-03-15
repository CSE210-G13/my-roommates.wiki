```javascript
import EditProfile from "@/components/EditProfile/EditProfile.js"
```

The `EditProfile` component is a layout of three smaller components, each of which take a specific part of the user profile and synchronize any changes with Firebase. This component is currently only used in the `profile` page to view and edit the logged in user's information. It doesn't require any props, although it does assume the user is logged in.

## `EditPersonalInformationForm`
![Screenshot from 2023-03-01 01-55-24](https://user-images.githubusercontent.com/47428697/222105879-f1d67a1b-da0b-40f6-ac0c-ef8ea98ac591.png)

The `EditPersonalInformationForm` contains the form to edit personal information like names and contact info. It is further divided into `ContactInfo` and `EditProfile` subcomponents.

## `EditRoommatePrefForm`
![Screenshot from 2023-03-01 01-55-36](https://user-images.githubusercontent.com/47428697/222107181-c9b9c155-b601-41f9-80dd-621761bd7451.png)

The `EditRoommatePrefForm` component contains the lifestyle and habits preferences for the user. (TODO: it should be renamed from RoommatePrefForm)

## `EditPropertyPrefForm`
![Screenshot from 2023-03-01 01-55-48](https://user-images.githubusercontent.com/47428697/222107193-f772a3e8-6828-4f30-9059-7a6bacaa784d.png)

The `EditPropertyPrefForm` component contains the property preferences for the user, such as budget.


