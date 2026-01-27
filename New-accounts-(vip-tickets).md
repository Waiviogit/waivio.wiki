Main task [#2138](https://github.com/Waiviogit/waivio/issues/2138)

**New Accounts** - page to make it easy for users to create new accounts or invite friends, the VIP tickets system supported by HiveOnBoard.com is proposed.
![image](https://github.com/user-attachments/assets/4dcc54fe-1bd3-482e-b1de-81bfa1abb1a0)
New Accounts Page details:
- **Title:** Create New Hive Accounts

- **Description:**
  In order to protect Hive from spam, blockchain witnesses have introduced a small one-time fee for new Hive accounts.
  When creating your first Hive account, you can do so [for free](https://hiveonboard.com/create-account) by confirming your mobile phone. If you prefer an anonymous account or need additional accounts, you can purchase HiveOnBoard VIP tickets.
  You can also help your friends open Hive accounts by giving them VIP tickets.
  VIP tickets can be securely shared via email or other digital means and are valid for activating a single new account via [HiveOnBoard.com](https://hiveonboard.com/). Once a VIP ticket has been used, it will no longer be valid and will be archived in the second table.
- **Buy VIP Tickets:**
  - **Title:** Buy VIP Tickets
  - **Quantity:** Input field for the number of tickets. Placeholder: "# of tickets"
  - **Calculation:** `{QUANTITY} X 5 HIVE = {sum} HIVE`
    - `{sum}` is dynamically generated based on the entered quantity.
  - **Button:** "Pay Now" button opens the "Transfer Funds" modal window.

![image](https://github.com/user-attachments/assets/a3e69aa1-6464-4f40-ab79-ab0abb23b5a9)

**Tables for VIP Tickets:**
1. **Active VIP Tickets Table:**
   - **Title:** Active VIP Tickets
   - **Purchased:** Displays the creation date of the ticket.
   - **VIP Ticket:** Displays the unique ID of the ticket with a link to "(add note)" or "edit" if a note already exists. Clicking opens the "Share VIP Ticket" modal window.
   - **Link:** Displays an "apply" link for directly creating an account.
   - **Share:** Displays a "details" link to the "Share VIP Ticket" modal window.
![image](https://github.com/user-attachments/assets/59f37547-5145-4ff2-9041-cbd200809caa)

2. **Used VIP Tickets Table:**
   - **Title:** Used VIP Tickets
   - **Purchased:** Displays the creation date of the ticket.
   - **VIP Ticket:** Displays the unique ID of the ticket with a link to "(add note)" or "edit" if a note already exists. Clicking opens the "Share VIP Ticket" modal window.

![image](https://github.com/user-attachments/assets/8bbb48f9-10a1-41f1-b251-ad1ad1f0eecc)

### Share VIP Ticket Modal Window:
- **Title:** Share VIP Ticket
- **Close:** Button to close the modal window.
- **VIP Ticket:** Displays "VIP ticket: {id}" where `{id}` is the ticket's unique ID.
- **Copy ID:** Button to copy the ticket ID.
- **Link:** Displays "VIP ticket link: {link}" where `{link}` is the HiveOnBoard link.
- **Copy Link:** Button to copy the link.
- **Note:** Textarea to enter a note. Placeholder: "Note to self".
- **QR-code:** QR code with a ticket link for easy access on a phone
- **Save:** Button to save changes, active if there are changes.
- **Cancel:** Button to cancel the action and close the modal window.

![image](https://github.com/user-attachments/assets/fb9bc8d3-7a4e-48f9-9e37-03d65fb5d3ec)


### Transfer Funds Modal Window
When the user clicks on "Pay now," a transfer modal window appears. The user must review the payment details and click "Continue" to confirm the transaction.
- The recipient is pre-selected as `waivio.vip`.
- The quantity is automatically adjusted based on the number of tickets selected for purchase.
- The currency is defaulted and locked to WAIV.
- Your balance is displayed and locked.
- The memo field is also locked.

![image](https://github.com/user-attachments/assets/866e7647-fb15-4db5-b6b4-1671710ccce4)


### Link
VIP ticket links look like this:
- WAIVIO:
[https://hiveonboard.com/create-account?ticket={ID}&redirect_url=https://www.waivio.com/&creator=vancouverdining](https://hiveonboard.com/create-account?ticket=%7BID%7D&redirect_url=https://www.waivio.com/&creator=vancouverdining)

- Social sites:
[https://hiveonboard.com/create-account?ticket={ID}&redirect_url=https://www.waivio.com/?vipticket_redirect_url=https://{socialDomain}/&creator=vancouverdining](https://hiveonboard.com/create-account?ticket=%7BID%7D&redirect_url=https://www.waivio.com/?vipticket_redirect_url=https://%7BsocialDomain%7D/&creator=vancouverdining)

The social sites URL includes a special parameter, vipticket_redirect_url, which allows redirection through Waivio to the social site.


### Additional information
- [VIP tickets / WAIV] change payment for VIP tickets from HIVE to WAIV. The price should be calculated dynamically based on 3 HIVE per ticket and at the rate of USD in WAIV. [#4709](https://github.com/Waiviogit/waivio/issues/4709)
- [VIP tickets / QR code] add display of URL as QR code to VIP ticket dialog so that it can be considered mobile immediately [#7346](https://github.com/Waiviogit/waivio/issues/7346)
- [social.gifts / VIP tickets] The return URL should be tailored to the site to encourage new users to return to it. [#6555](https://github.com/Waiviogit/waivio/issues/6555)
- [VIP tickets / URL] In the link for VIP tickets (including the QR code), you need to add the instruction "&creator=vancouverdining" [#8119](https://github.com/Waiviogit/waivio/issues/8119)
- [VIP / redirect] Accounts are being created, but the redirect has stopped working. Perhaps there's a way to combine parameters to make everything work. [#8143](https://github.com/Waiviogit/waivio/issues/8143)