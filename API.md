<p>I used the programming quotes api to get some users from the api <a href="https://programming-quotes-api.herokuapp.com/index.html" target="_blank">Programming quotes API</a></p>

<p>I used the javascript fetch method to get the desired results</p>

```
const url = " https://www.balldontlie.io/api/v1/players";
const userContainer = document.querySelector(".user-container");

const fetchData = async () =>{
	const response = await fetch(url);
	const res = await response.json();

	const users = res.data;

	users.forEach(user => {
        
		let html = `                
        <div class="user">
            <div class="user-img"></div>
            <span>${user.first_name}</span>
        </div>`;

		userContainer.insertAdjacentHTML('beforeend', html);

	});
};

fetchData();
```

<p>Next i loop over the response and insert it in the html</p>

```
	const users = res.data;

	users.forEach(user => {
        
		let html = `                
        <div class="user">
            <div class="user-img"></div>
            <span>${user.first_name}</span>
        </div>`;

		userContainer.insertAdjacentHTML('beforeend', html);

	});
```

<p>The results gets displayed on the users page</p>

<p align="center">
    <img src="images/api.png">
</p>