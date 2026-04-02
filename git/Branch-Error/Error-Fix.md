## Explanation

In Git, a branch is just a **pointer to a commit**.

When you run:

Git initializes a repository, but **no commits exist yet**.  
Since there is no commit:

- The `main` branch does not have a commit to point to
- `HEAD` is not attached to any valid branch
- Any operation involving branches will fail

👉 This is why Git throws errors when trying to:
- create a new branch
- checkout `main` or `master`

---

## 🛠️ Solution

You must create the **first commit** to initialize the branch properly.

### Steps:

After this:
- `main` branch becomes valid
- `HEAD -> main` is established
- You can now create and switch branches

## 📌 Key Takeaway

- A **branch cannot exist without a commit**
- Always make an **initial commit before working with branches**