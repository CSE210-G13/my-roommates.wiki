![propInfo](https://user-images.githubusercontent.com/47428697/225246172-3dbb98e3-a1c6-493f-ba4b-10157cf9dfd9.png)


The `property/uid` page displays information about a property. It uses [NextJS's dynamic routing](https://nextjs.org/docs/routing/dynamic-routes) to make this page accessible for any property. A url `roomies.com/property/12345` will access the property with uid `12345` in the database and display it.

The property displaying logic is not within a component - the logic is in the page itself.

## Components Used
- [NavBar](https://github.com/CSE210-G13/my-roommates/wiki/Developer-Manual:-Components:-NavBar)
- [RoommateGrid](https://github.com/CSE210-G13/my-roommates/wiki/Developer-Manual:-Components:-RoommateGrid)
