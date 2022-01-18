Schema

## `users`
```
  username: {
    type: String,
    required: true
  },
  email: {
    type: String,
    required: true
  },
  bio: {
    type: String
  },
  password: {
    type: String,
    required: true
  },
  profile_photo_url: {
      type: String,
  }
}, {
  timestamps: true
}
```

## `entries`
```
    entry_photo_url: {
        type: String,
        required: true
    },
    message: {  
        type: String,
        required: true
    },
    location: { type: Object,
        longitude: {
            type: Number,
            required: true
        },
        latitude: {
            type: Number,
            required: true
        }
    },
    location_id: String,

    user: {
        type: Schema.Types.ObjectId,
        ref: User
    }
}, {
    timestamps: true
}
```

## `followers`
```
    user_id: {
        type: Number,
        required: true
    },
    followers: {
        type: Array,
        required: true
    }
```

## `quests`
```
    creator: {
        type: String,
        required: true
    },
    name: {  
        type: String,
        required: true
    },
    locations: {  
        type: Array,
        required: true
    },
    description: {  
        type: String,
        required: true
    }
