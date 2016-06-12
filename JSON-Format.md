## JSON
#### JSON Format: User

```
google: {
  id: String,
  email: String,
  name: String
},
description: String,
money: Number,
skills: [skillSchema],
reviews: [reviewSchema],
rate: Number,
skypeID: String,
lastLoggedIn: Number
```

#### JSON Format: Skill (skillSchema)
```
name: String
```

#### JSON Format: Review (reviewSchema)
```
stars: Number
```