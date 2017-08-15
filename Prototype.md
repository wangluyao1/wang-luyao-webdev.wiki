<h2>Prototype</h2>
https://what-we-eat.herokuapp.com/#!/ 
<h3> User to User Relation</h3>
<b>Restaurant manager</b><br>
1. Followed or unfollowed by general users<br>
2. Message other users<br>
<br>
<b>General User</b><br>
1. Followed or unfollowed by other general users<br>
2. Follow, unfollow or message restaurant manager or other general users<br>
<br>
<h3>Test for User to User Relation</h3>
<b>Restaurant manager</b><br>
alice/alice<br>
<br>
1.Follow bob.<br>
Expected result: <br>
a. bob's followers have alice<br>
b. alice's followings have bob<br>
<br>
2.Unfollow bob<br>
a. alice is removed in bob's followers<br>
b. bob is removed in alice's followings<br>
<br>
3.Message bob<br>
<br>
<b>General User</b><br>
bob/bob<br>
<br>
1.Follow alice<br>
a. alice's followers have bob<br>
b. bob's followings have alice<br>
<br>
2.Unfollow alice<br>
a. bob is removed in alice's followers<br>
b. alice is removed in bob's followings<br>
<br>
3.Message alice<br>
a. bob's sended messages have this message<br>
b. alice's received messages have this message<br>

<h3>User to Domain Relation</h3>
<b>Restaurant Manager</b><br>
1. Can create and Edit menu of his restaurants.<br>
2. Can comment or like general users' public posts.<br> 
<br>
<b>General User</b>
1. Have restaurant lists.<br>
2. Have public posts(review) and private posts.<br>
3. Can comment or like other general users' public posts. <br>
4. Can follow and like restaurant lists.<br>
<br>
<h3>Test for User to Domain Relation</h3>
<b>Restaurant Manager</b>
alice/alice<br>
1. CRUD his restaurants<br>
2. comment generl users' posts<br>
a. alice's comments have this comment<br>
b. this post's comments have this comment<br>
<br>
3. like generl users' posts<br>
a. alice's likes have this like<br>
b. this post' likes have this like<br>
<br>
<b>General User</b><br>
bob/bob<br>
1. CRUD restaurant lists<br>
2. CRUD posts about restaurant<br>
3. Comment other gereral users' posts<br>
a. bob's comments have this comment<br>
b. this post's have this comment<br>
<br>
4. Like other gereral users' posts<br>
a. bob's likes have this comment<br>
b. this post's likes have this like<br>
<br>
5. Like other gereral users' restaurant list<br>
a. bob's likes of this restaurant list have this comment<br>
b. this restaurant list's likes have this like<br>
