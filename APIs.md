## **Be careful with authentication**

## Friends

- Fetch friend list: uid -> list[uid, name]
- Fetch friend requests: uid -> list[uid, name]
- Send friend request: uid, uid -> enum[status]
- Approve friend request: uid, uid -> enum[status]
- Deny friend request: uid, uid -> enum[status]
- Fetch friend profile: uid, uid -> profile

## Sign in/up

- Sign up: name, email, pwd -> enum[status], uid, cookie
- Sign in: email, pwd -> enum[status], uid, cookie
- Log out: uid -> enum[status]

## Profile

- Fetch user profile: uid -> profile
- Set default schedule: uid, schedule -> enum[status]