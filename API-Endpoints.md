## API Calls

#### (GET) Get User by ID
```
/getUserByID/<id>
```
Will return the Google user with the ID `<id>` inside the User schema

#### (GET) Get Users by Skill
```
/findUsersBySkill/<skill>
```
Will return an array of all the Google users with skill `<skill>`.

#### (POST) Create new User
```
/newUser/
```
With body fields as `x-www-form-urlencoded`:
- `id` (From Google)
- `email` (From Google)
- `name` (From Google)
- `skills`
- `rate` 
- `skypeID`

#### (POST) Add Review for User
```
/addReview`
```
With body fields as `x-www-form-urlencoded`:
- `id` (From Google)
- `review` Stars to rate
