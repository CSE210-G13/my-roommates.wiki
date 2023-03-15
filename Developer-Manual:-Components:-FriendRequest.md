```javascript
import FriendList from '@/components/FriendRequest';
```

![](https://user-images.githubusercontent.com/42155661/224597842-f470722a-3417-419f-af38-7c9c114c65af.png)

The `FriendRequest` component lists a friend request from another user. It's visible from the "Friends" page of the app. As props, it takes in `isRequest` (is it a request, or someone you have accepted the request from?), the `uid` of the person requesting, the `userInfoUID` of the currently logged in user, and a callback method for what should happen when a request is accepted.