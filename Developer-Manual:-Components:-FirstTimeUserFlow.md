```javascript
import FirstTimeUserFlow from '@/components/FirstTimeUserFlow';
```

The FirstTimeUserFlow is a component that creates a three step form for user signup. It's designed to receive the information for a user's profile and send it to the database. It doesn't require any props, although it does assume the user is logged in.

### FirstTimeUserFlow
This component creates the form and is responsible for submitting the data to Firebase, but is not responsible for the questions being displayed. Those are split between the following three components:

## Questions

### PersonalInfoForm
![](https://user-images.githubusercontent.com/47428697/221762221-8f212edf-78a5-46b3-a33d-fa27f97d4d4b.png)

This component is the 1st step and asks for personal information, such as name and school year.

### RoommatePrefForm
![image](https://user-images.githubusercontent.com/47428697/222202304-a785cad8-a7c2-40a7-9035-d066f87c4f7e.png)

This component is the 2nd step and asks for the user's lifestyle and habit preferences.

### PropertyPrefForm
![](https://user-images.githubusercontent.com/47428697/221762423-729f3142-4d57-46ea-b539-aecbc24ed597.png)

This component is the 3rd step and asks for the user's property preferences.

