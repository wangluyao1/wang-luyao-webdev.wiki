<h2>Prototype</h2>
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
Expected result: <br>
a. alice is removed in bob's followers<br>
b. bob is removed in alice's followings<br>
<br>
3.Message bob<br>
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