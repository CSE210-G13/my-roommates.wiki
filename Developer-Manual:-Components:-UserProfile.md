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
![Carousel](https://user-images.githubusercontent.com/47428697/224435792-9760032e-9f72-4a94-ad7f-3c11bce91030.png)

This component takes in a list of properties, and renders them into a Carousel of PropertyCards.

The rest of the components are small utility components.