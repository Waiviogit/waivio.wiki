## FAQ Page (Admin → AI Assistant → FAQ)

### Overview

The **FAQ** page is an admin tool used to manage a special set of **Question & Answer (Q&A)** entries that train and support the **Waivio AI Assistant**.
These FAQs are designed to help the assistant respond correctly to **technical and platform-related questions** from users.

Admins can:

* **Add new FAQ items**
* **Edit existing FAQ items**
* **Delete FAQ items**
* Apply changes to the AI Assistant using **Update AI Assistant**

---

## Page Layout

### 1) Header

At the top of the page you can see:

* **FAQ** title
* A short description explaining that this section allows admins to add custom FAQs to teach the AI Assistant.

---

## Main Controls

### ✅ Add Q&A Button

**Button:** `+ Add Q&A`
Opens a modal window where a new FAQ item can be created.

**Used for:**

* Adding new technical questions and correct answers
* Extending AI Assistant knowledge using structured Q&A

---

### ✅ Update AI Assistant Button

**Button:** `Update AI Assistant`
This applies the latest FAQ changes so the AI Assistant can use them when answering questions.

When clicked, a confirmation popup appears:

**Modal: “Update AI Assistant”**

* Message: confirms that updated information will be applied
* Buttons:

  * `Cancel` (closes modal)
  * `Update` (applies changes)

---

## Filters and Search

### 🔍 Search Field

**Field:** `Search question or answer...`
Allows searching FAQ items by text contained in either:

* Question
* Answer

---

### 🏷 Topic Dropdown

**Dropdown:** `All topics`
Filters the list by FAQ topic/category.

Examples of topics shown in the table:

* `general`
* `Waivio General`

---

### 📄 Page Size Dropdown

**Dropdown:** e.g., `5`
Controls how many FAQ items are shown per page.

---

## FAQ Table

The FAQ list is displayed in a table with 3 columns:

### 1) Question

Shows the FAQ question title and a preview of the answer content underneath.

If the answer is long, the entry displays:

* truncated text
* **“Show more”** link to expand it inside the table preview

---

### 2) Topic

Shows the topic label assigned to this Q&A entry
(e.g., `general`, `Waivio General`).

---

### 3) Actions

Each FAQ item includes two actions:

* **Edit** — opens the edit modal to update the Q&A
* **Delete** — opens confirmation modal to remove the FAQ

---

## Modals (Pop-up Windows)

### 1) Add Q&A Modal

**Title:** `Add Q&A`

**Fields:**

* **Question** — single-line input
* **Answer** — multi-line text area
* **Add image** — optional image upload/attachment
* **Topic** — dropdown selection

**Buttons:**

* `Cancel` — closes without saving
* `Add` — saves a new FAQ entry

---

### 2) Edit Q&A Modal

**Title:** `Edit Q&A`
Opens when clicking **Edit** on an existing Q&A.

**Fields:**

* **Question** — editable field containing the current question
* **Answer** — editable field containing the current answer
  (can also include inserted image links)
* **Add image** — attach or remove image
* **Topic** — editable dropdown

**Buttons:**

* `Cancel` — exits without saving
* `Save` — saves changes to the FAQ item

---

### 3) Delete FAQ Confirmation Modal

**Title:** `Delete FAQ`

**Message:** `Are you sure you want to delete this FAQ?`

**Buttons:**

* `Cancel` — closes modal without deleting
* `OK` — permanently deletes the FAQ item

---

## Pagination

At the bottom of the table there are controls for navigating through FAQ pages:

* `<< First`
* `< Prev`
* Page number indicator (e.g., **Page 1**)
* `Next >`

---

## FAQ Management Workflow

### Add a new FAQ

1. Click **+ Add Q&A**
2. Fill in **Question** and **Answer**
3. (Optional) Add an image
4. Select a **Topic**
5. Click **Add**
6. Click **Update AI Assistant** to apply changes

---

### Edit an existing FAQ

1. Click **Edit** on a row
2. Update question/answer/topic/image as needed
3. Click **Save**
4. Click **Update AI Assistant**

---

### Delete an FAQ

1. Click **Delete** on a row
2. Confirm by clicking **OK**
3. Click **Update AI Assistant** if required

---
![image](https://github.com/user-attachments/assets/dda2deab-e205-4824-a339-c697ad8b3078)
![image](https://github.com/user-attachments/assets/8b7fcb0f-0761-4b83-abe0-ac4778dc9db7)
![image](https://github.com/user-attachments/assets/37bcaf65-4de8-4abd-9d7e-a1851535801d)
![image](https://github.com/user-attachments/assets/46d94fc1-9378-4bb1-a87f-f9df244e077b)
![image](https://github.com/user-attachments/assets/ad9efe35-2141-4f2b-b49d-03d29dcde049)


## Additional information
- [admin / ai] Add AI Assistant statistics: FAQ tab. [#7961](https://github.com/Waiviogit/waivio/issues/7961) [#7868](https://github.com/Waiviogit/waivio/issues/7868)