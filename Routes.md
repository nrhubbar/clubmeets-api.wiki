#Club-meets
##User
####GET /user/:userId

Returns
```js
{
    status:int,
    name:String,
    picture:image,
    schoolId:String,
    clubs:clubId[]
}
```
***
####POST /user

Body
```js
{
    name:String,
    email:email,
    password:String
}
```

Returns
```js
{
    status:int,
    userId:String
}
```
***
####PUT /user/:userId

Body
```js
{
    status:int,
    name:String,
    picture:image,
    schoolId:String,
    clubs:clubId[]    
}
```

Returns
```js
{
    status:int,
    userId:String,
    clubs:clubId[]
}
```
***
####POST /user/login

Body
```js
{
    email:String,
    password:String
}
```
Returns
```
{
    status:int,
    userId:String,
    clubs:clubId[],
    name:String,
    picture:image,
    schoolId:String   
}
```
---
##Clubs
####GET /club/clubId
Returns
```js
{
    schoolId:String,
    Name:String,
    description:String
}
```