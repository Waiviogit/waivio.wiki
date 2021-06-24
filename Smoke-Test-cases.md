<table> 
  <tr>
     <th>ID</th>
     <th>Priority</th>
     <th>Summary</th>
     <th>Precondition</th>
     <th>Steps</th>
     <th>Expected</th>
<tr/>
<tr>
    <td>1</td>
    <td></td>
    <td>Check that user can log in as a hive user</td>
    <td> <ol>
<li>Hive autorization page opened</li>
<li>User {user} registered </li>
</ol> </td>
<td><ol>
<li>Fill every fields with {user} credentials </li>
<li>Click button "login"</li>
    <td>{user} authorized, opened "MY FEED" page</td>
</tr>
<tr>
<td>2</td>
    <td></td>
    <td>Check that hive user can log out</td>
    <td> <ol>
<li>User authorized</li>
</ol> </td>
    <td><ol>
<li>Click on dropdown in header</li>
<li>Click on button logout</li>
    <td>User unauthorized,appear "MY FEED" page(unauthorized view)</td>
</tr>
<td>3</td>
    <td></td>
    <td>Check that google guest user can log out</td>
    <td> <ol>
<li>User authorized</li>
</ol> </td>
    <td><ol>
<li>Click on dropdown in header</li>
<li>Click on button logout</li>
    <td>User unauthorized,appear "MY FEED" page(unauthorized view)</td>
</tr>
<tr >
<td>4</td>
    <td></td>
    <td>Check that facebook guest user can log out</td>
    <td> <ol>
<li>User authorized</li>
</ol> </td>
    <td><ol>
<li>Click on dropdown in header</li>
<li>Click on button logout</li>
    <td>User unauthorized,appear "MY FEED" page(unauthorized view)</td>
</tr>
<tr>
<td>5</td>
    <td></td>
    <td>Check that user can log in as a google guest</td>
    <td> <ol>
<li>User registered in google</li>
<li>MY FEED page opened</li>
</ol> </td>
    <td><ol>
<li>Click on dropdown in header</li>
<li>Choose google</li>
<li>Enter registered credentials</li>
</ol></td>
<td>User authorized, opened "MY FEED" page</td>
</tr>
<tr>
<td>6</td>
    <td></td>
    <td>Check that user can log in as a facebook guest</td>
    <td> <ol>
<li>User registered in facebook</li>
<li>"MY FEED" page opened</li>
</ol> </td>
    <td><ol>
<li>Click on dropdown in header</li>
<li>Choose facebook</li>
<li>Enter registered credentials</li>
</ol></td>
<td>User authorized, opened "MY FEED" page</td>
</tr>
<tr>
<td>7</td>
    <td></td>
    <td>Check that user can see feeds on "MY FEED" page</td>
    <td> <ol>
<li>User authorized</li>
<li>"MY FEED" page opened</li>
</ol> </td>
    <td><ol>
<li>Pay attention on "MY FEED" page</li>
</ol></td>
<td>The are feeds list on a page, with posts and reviews</td>
</tr>
<tr>
<td>8</td>
    <td></td>
    <td>Check that user can create campaign</td>
    <td> <ol>
<li>Hive user authorized</li>
<li>Rewards page opened</li>
</ol> </td>
    <td><ol>
<li>Click on create tab</li>
<li>Fill every required field and click "Create"</li>
</ol></td>
<td>Campaign created with status "pending", opened "Manage" tab </td>
   </tr>
<tr>
<td>9</td>
    <td></td>
    <td>Check that hive user can create website</td>
    <td> <ol>
<li>Hive user authorized</li>
<li>Tools page opened</li>
</ol> </td>
    <td><ol>
<li>Click on create tab</li>
<li>Fill every required field and click "Create new website"</li>
</ol></td>
<td>Website created with status "pending", opened configuration tab" </td>
</tr>
<tr>
<td>10</td>
    <td></td>
    <td>Check that hive user can transfer HIVE to another hive user</td>
    <td> <ol>
<li>Hive user authorized</li>
<li>Profile page opened</li>
</ol> </td>
    <td><ol>
<li>Click on "wallet" tab</li>
<li>Click on "transfer" button</li>
<li>Fill the form in opened modal window</li>
<li>Click "continue button"</li>
<li>Click "continue button" on Confirm transaction page</li>
<li>Fill form of authorization click login</li>
<li>Click "approve" on confirm transaction page</li>
</ol></td>
<td>Appear notification "Your transaction is on the way! Here is the ID of the transaction:"ID"" </td>
</tr>
<tr>
<td>11</td>
    <td></td>
    <td>Check that hive user can like post of another hive user from its user`s page</td>
    <td> <ol>
<li>User authorized</li>
<li>"MY FEED" page opened</li>
<li>There are posts on a page</li>
<li>User has hive power in wallet</li>
</ol> </td>
    <td><ol>
<li>Open hive user's page</li>
<li>Click on like button</li>
<li>Choose worth of vote</li>
<li>Click confirm</li>
</ol></td>
<td>Post liked</td>
</tr>
<tr>
<td>12</td>
    <td></td>
    <td>Check that hive user can flag another hive user's post from its user`s page</td>
    <td> <ol>
<li>User authorized</li>
<li>"MY FEED" page opened</li>
<li>User has liked post</li>
</ol> </td>
    <td><ol>
<li>Click on "3 dots"</li>
</o>Click "Flag post"</td>
<td>Post flaged and appear unflag button</td>
</tr>
<tr>
<td>13</td>
    <td></td>
    <td>Check that user can find objects in search field in header</td>
    <td> <ol>
<li>User authorized</li>
<li>"MY FEED" page opened</li>
</ol> </td>
    <td><ol>
<li>Click on search field in header</li>
<li>Enter {objectName} in search field </li>
</ol></td>
<td>Appeared dropdown with results of search with {objectName}</td>
</tr>
<tr>



<td>14</td>
    <td></td>
    <td>Check that user can see content in "Trending" tab</td>
    <td> <ol>
<li>"MY FEED" page opened</li>
</ol> </td>
    <td><ol>
<li>Click on "Trending" tab </li>
<li>Look through on the page</li>
<td>The posts filtered by amount of payout</td>
</tr>


<td>15</td>
    <td></td>
    <td>Check that user can see content in "Hot" tab</td>
    <td> <ol>
<li>"MY FEED" page opened</li>
</ol> </td>
    <td><ol>
<li>Click on "Hot" tab </li>
<li>Look through on the page</li>
<td>The posts filtered by amount of comments</td>
</tr>

<tr>
<td>16</td>
    <td></td>
    <td>Check that user can see content in "New" tab</td>
    <td> <ol>
<li>"MY FEED" page opened</li>
</ol> </td>
    <td><ol>
<li>Click on "New" tab </li>
<li>Look through on the page</li>
<td>The posts filtered by time of adding</td>
</tr>

<tr>
<td>17</td>
    <td></td>
    <td>Check that hive user can follow another hive user from it's user page </td>
    <td> <ol>
<li>User authorized</li>
<li>"MY FEED" page opened</li>
</ol> </td>
    <td><ol>
<li>Open user page</li>
<li>Click "Follow" button</li>
<li>Refresh page</li>
<td>User following</td>
</tr>
<tr>
<td>18</td>
    <td></td>
    <td>Check that hive user can unfollow another hive user from it's user page </td>
    <td> <ol>
<li>User authorized</li>
<li>"MY FEED" page opened</li>
<li>User followed another user</li>
</ol> </td>
    <td><ol>
<li>Open followed user`s page</li>
<li>Click "Following" button</li>
<li>Refresh page</li>
<td>User unfollowed</td>
</tr>
<tr>
<td>19</td>
    <td></td>
    <td>Check that hive user can write comments on review posts on author page </td>
    <td> <ol>
<li>User authorized</li>
<li>"MY FEED" page opened</li>
</ol> </td>
    <td><ol>
<li>Open hive user`s page</li>
<li>Enter some text into comment field</li>
<li>Click on send button</li>
<li>Refresh the page</li>
<td>Sent comment appear under post</td>
</tr>
<tr>
<td>20</td>
    <td></td>
    <td>Check that user can share content on facebook</td>
    <td> <ol>
<li>User registered in facebook</li>
<li>"MY FEED" page opened</li>
</ol> </td>
    <td><ol>
<li>Click on trending tab</li>
<li>Find review post </li>
<li>Click on "3 dots" button</li>
<li>Click on "Share to Facebook"</li>
<li>Click on Send button</li>
<td>Shared post appear on user page on facebook</td>
</tr>
<tr>
<td>21</td>
    <td></td>
    <td>Check that user can reblog content on twitter</td>
    <td> <ol>
<li>User registered in twitter</li>
<li>"MY FEED" page opened</li>
</ol> </td>
    <td><ol>
<li>Click on trending tab</li>
<li>Find review post </li>
<li>Click on "3 dots" button</li>
<li>Click on "Share to twiter"</li>
<li>Click on Send button</li>
<td>Shared post appear on user page on twitter</td>
</tr>
<tr>
<td>22</td>
    <td></td>
    <td>Check that hive user can reblog review posts from object's pages</td>
    <td> <ol>
<li>User authorized</li>
<li>REWARDS page opened</li>
</ol> </td>
    <td><ol>
<li>Click on All tab</li>
<li>Click on Earn "price" USD button </li>
<li>Click on "Reserve" button </li>
<li>Repeat step 3</li>
<li>Click on "Write review" button</li>
<li>Repeat step 6</li>
<li>Write text of review</li>
<li>Click on button"Ready to publish"</li>
<li>Add Hashtag and click on checkbox</li>
<li>Click on button publish</li>
<li>Click on submit button</li>
<td>Review appear on object page</td>
</tr>
<tr>
<td>23</td>
    <td></td>
    <td>Check that hive user who reserved company and fit the requirements can write review</td>
    <td> <ol>
<li>User authorized</li>
<li>REWARDS page opened</li>
</ol> </td>
    <td><ol>
<li>Click on All tab</li>
<li>Click on Earn "price" USD button </li>
<li>Click on "Reserve" button </li>
<li>Repeat step 3</li>
<li>Click on "Write review" button</li>
<li>Repeat step 6</li>
<li>Write text of review</li>
<li>Click on button"Ready to publish"</li>
<li>Click on button publish</li>
<li>Click on submit button</li>
<td>User wrote review for a company</td>
</tr>
<tr>
<td>24</td>
    <td></td>
    <td>Check that guest user who reserved company and fit the requirements can write review</td>
    <td> <ol>
<li>User authorized through google/twitter</li>
<li>REWARDS page opened</li>
</ol> </td>
    <td><ol>
<li>Click on All tab</li>
<li>Click on Earn "price" USD button </li>
<li>Click on "Reserve" button </li>
<li>Repeat step 3</li>
<li>Click on "Write review" button</li>
<li>Repeat step 6</li>
<li>Write text of review</li>
<li>Click on button"Ready to publish"</li>
<li>Click on button publish</li>
<li>Click on submit button</li>
<td>User wrote review for a company</td>
</tr>
<tr>
<td>25</td>
    <td></td>
    <td>Check that sponsor can pay for review</td>
    <td> <ol>
<li>User authorized</li>
<li>Sponsor created campaign</li>
<li>Sponsor received review</li>
</ol> </td>
    <td><ol>
<li>Click on payables tab</li>
<li>Click on pay "price" HIVE button </li>
<li>Click "continue button" on Confirm transaction page</li>
<li>Fill form of authorization click login</li>
<li>Click "approve" on confirm transaction page</li>
<td>Author of review received HIVE</td>
   </tr>
<tr>
<td>26</td>
    <td></td>
    <td>Check that user can create report in reports - rewards tab  </td>
    <td> <ol>
<li>User authorized</li>
<li>REWARDS page opened</li>
</ol> </td>
    <td><ol>
<li>Click on reports tab</li>
<li>Fill Sponsor field </li>
<li>Click "Submit" button</li>
<td>Appear list of sponsors transactions</td>
</tr>
<tr>  
<td>27</td>
    <td></td>
    <td>Check that hive user can see all objects on a map on reward page, all tab</td>
    <td> <ol>
<li>User authorized</li>
<li>REWARDS page opened</li>
</ol> </td>
    <td><ol>
<li>Click on All tab</li>
<li>Pay attention on a map</li>
<td>There are objects on a map</td>
</tr>
<tr>
<td>28</td>
    <td></td>
    <td>Check that hive user can change interface language in settings</td>
    <td> <ol>
<li>Hive user authorized</li>
<li>"MY FEED" page opened</li>
</ol> </td>
    <td><ol>
<li>Click on dropdown in header </li>
<li>Choose Setting</li>
<li>Click on Interface language dropdown</li>
<li>Click on needed language</li>
<li>Click "save" button</li>
<td>language appear in a field, interface translated</td> 
</tr>
<tr>
<td>29</td>
    <td></td>
    <td>Check that hive user can change content language</td>
    <td> <ol>
<li>Hive user authorized</li>
<li>"MY FEED" page opened</li>
</ol> </td>
    <td><ol>
<li>Click on dropdown in header </li>
<li>Choose Setting</li>
<li>Enter in field "Content language preferences" needed language</li>
<li>Click "save" button</li>
<td>language appear in a field</td> 
</tr>
<tr>
<td>30</td>
    <td></td>
    <td>Check that hive user can add another hive user to blacklist in rewards tab</td>
    <td> <ol>
<li>User authorized</li>
<li>Rewards page opened</li>
</ol> </td>
<td><ol>
<li>click on Blacklist tab </li>
<li>Enter in "Add user to the blacklist" field name of user </li>
<li>Click on add button</li>
<td>User added to blacklist</td> 
</tr>
<tr>
<td>31</td>
    <td></td>
    <td>Check that hive user can add review post to bookmarks from feed</td>
    <td> <ol>
<li>User authorized</li>
<li>"MY FEED" page opened</li>
</ol> </td>
<td><ol>
<li>Click on Trending tab  </li>
<li>Clisk on "3 dots" button</li>
<li>Click add to bookmarks</li>
<td>Post is added to bookmarks</td> 
</tr>
</table>