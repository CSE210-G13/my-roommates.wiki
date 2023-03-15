![](https://user-images.githubusercontent.com/47428697/221920436-9cb0e6a2-6de1-44ba-bf83-c0364aa2d4bd.png)

The `property/uid` page displays information about a property. It uses [NextJS's dynamic routing](https://nextjs.org/docs/routing/dynamic-routes) to make this page accessible for any property. A url `roomies.com/property/12345` will access the property with uid `12345` in the database and display it.

The property displaying logic is not within a component - the logic is in the page itself.

## Components Used
- [NavBar](https://github.com/CSE210-G13/my-roommates/wiki/Developer-Manual:-Components:-NavBar)
- [RoommateGrid](https://github.com/CSE210-G13/my-roommates/wiki/Developer-Manual:-Components:-RoommateGrid)
