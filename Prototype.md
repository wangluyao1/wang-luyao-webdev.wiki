<h2>Prototype</h2>
https://what-we-eat.herokuapp.com/#!/ 
<h3> User to User Relation</h3>
<b>Restaurant manager</b><br>
1. Followed or unfollowed by users<br>
2. Follow or unfollow users<br>
<br>
<b>General User</b><br>
1. Followed or unfollowed by other general users<br>
2. Follow or unfollow users<br>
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
<h3>User to Domain Relation</h3>
<b>Restaurant Manager</b><br>
1. Can create and Edit info of his restaurants.<br>
2. Can manage plates in his restaurant.<br> 
<br>
<b>General User</b>
1. Have star restaurant list.<br>
2. Have public posts(review) and private posts.<br>
3. Can star restaurant.<br>
<br>
<h3>Test for User to Domain Relation</h3>
<b>Restaurant Manager</b>
alice/alice<br>
1. CRUD his restaurants<br>
2. CRUD plates in his restaurants<br>
<br>
<b>General User</b><br>
bob/bob<br>
1. manage favorite restaurant list<br>
2. CRUD posts about restaurant<br>
