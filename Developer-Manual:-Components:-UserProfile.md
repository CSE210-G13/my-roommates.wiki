```javascript
import UserProfile from '@/components/UserProfile';
```


The `UserProfile` component is used to display user profiles. It takes a user as a property, and renders the entire profile in a Grid. It is split into four subcomponents:

### UserHeader
![UserHeader](https://user-images.githubusercontent.com/47428697/222219532-5c4df866-86c8-4f06-8c3b-809c26b6188e.png)
This component renders the personal information about the user, including the user name and profile picture.

### UserHabits
![UserHabits](https://user-images.githubusercontent.com/47428697/222219801-72f3ea38-1873-4106-9274-0406194c6b54.png)

This component renders the User's lifestyle and habits.

### UserPropertyPref
![PropertyPref](https://user-images.githubusercontent.com/47428697/222219621-8e958da7-6eaa-4280-a77e-263d32f0a722.png)


This component renders the User's property preferences.

### PropertyCarousel
![Carousel](https://user-images.githubusercontent.com/47428697/222219494-02e4be14-e2dd-448f-96f5-3c7a8a7e372e.png)

This component takes in a list of components, and renders them into a Carousel with a title. This will take in a list of properties and render them into small cards.

The rest of the components are small utility components.

