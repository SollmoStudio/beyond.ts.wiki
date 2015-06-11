# Using Schema
* Use `require('db/schema')` object

# Constructor

### Arguments
| argument | type   | description        | optional |
|----------|--------|--------------------|----------|
| version  | Int    | version of schema  | required |
| fields   | Object | fields information | required |

### Result
* Schema object

### Example
```javascript
var Schema = require('db/schema');
var Collection = require('db/collection');
var Type = require('db/schema/type');

var ItemSchema = new Schema(1 /* version */, {
    itemname: { type: Type.string },
    type: { type: Type.string }
})

var ItemCollection = new Collection("game.item", ItemSchema);

var CharacterSchema = new Schema(1 /* version */, {
    name: { type: Type.string },
    level: { type: Type.int },
    type: { type: Type.string }
})

var ProfileSchema = new Schema(1 /* version */, {
    realname: { type: Type.string },
    email: { type: Type.string, nullable: true }
})

var UserSchema = new Schema(1 /* version */, {
    username: { type: Type.string },
    password: { type: Type.string },
    chips: { type: Type.int, min: 0, max: 999999 },
    profile: { type: Type.embedding, schema: ProfileSchema },
    items: { type: Type.array, elementType: { "type": Type.objectId } },
    characters: { type: Type.array, elementType: { "type": Type.embedding, schema: CharacterSchema } }
});
```

# Methods
* None

# Data Types
* `boolean`: A boolean type, which can be used for the values true and false: `{ "x": true }`
* `float`: 64-bit floating point numbers: `{ "x": 3.14 }`
* `integer`: 4-byte signed integers: `{ "x" : 3 }`
* `string`: Any string of UTF-8 characters: `{ "x": "foobar" }`
* `date`: Milliseconds since the epoch. The time zone is not stored: `{ "x" : new Date() }`
* `array`: Sets of lists of values: `{ "x": ["a", "b", "c"] }`
* `embedding`: Embedding another schema.
* `objectId`: Object ID of other collection.

# Options
* `nullable`
* `default`
 * Set the default value.
* `min`, `max`
 * The minimum and maximum value for numerics
 * For `float`, `integer` and `date` types.
* `embedding`
 * The schema of the document.
 * Only for `embedding` type.
* `elementType`
 * Type of the array element.
 * Only for `array` type.