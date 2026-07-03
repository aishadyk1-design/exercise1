# Check Your Password

## Introduction

Functions can be used to check user information before returning a result.

## Steps

1. Create a function called `checkPassword`.

```javascript
function checkPassword(password) {

}
```

2. Write an `if...else` statement.

```javascript
if (password === "alyusr123") {

} else {

}
```

3. If the password is correct, return:

```javascript
return "Access Granted";
```

4. Otherwise, return:

```javascript
return "Access Denied";
```

5. Call the function with the argument `"alyusr123"`.

```javascript
const status = checkPassword("alyusr123");
```

6. Print the result.

```javascript
console.log(status);
```

## Expected Output

```bash
Access Granted
```

<details>
<summary>Full Code</summary>

```javascript
function checkPassword(password) {
  if (password === "alyusr123") {
    return "Access Granted";
  } else {
    return "Access Denied";
  }
}

const status = checkPassword("alyusr123");
console.log(status);
```

</details>
