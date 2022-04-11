<p>On the client side of my project I came up with a nice function where the users password is being properly validated.</p>

```
const register = document.getElementById("register");
const password = document.getElementById("password");
const span = document.querySelector(".password-error");

console.log(password);

register.addEventListener('submit', (e) => {

    const passwordLength = 7;


    if(password.value.length < passwordLength){
        password.classList.add("error");
        span.innerText = "Password should atleast contain 7 letters";
        e.preventDefault();

    }else if(password.value.search(/[a-z]/i) < 0){
        password.classList.add("error");
        span.innerText = "Password must contain atleast one letter";
        e.preventDefault();

    }else if(password.value.search(/[0-9]/) < 0){
        password.classList.add("error");
        span.innerText = "Password must contain one digit";
        e.preventDefault();

    }else if(password.value.search(/[!@#$%^&*]/) < 0){
        password.classList.add("error");
        span.innerText = "Password must contain one special character";
        e.preventDefault();

    }else{
        console.log("heel goed!");
    }

});
```

<p>the above code checks if the user password is a certain length, checks if the password contains special character numbers and letters</p>
<p>Then it will be displayed on the frontend like this</p>

<p align="center">
    <img src="images/error1.png">
    <img src="images/error2.png">
    <img src="images/error3.png">
</p>