# Basic API Request
The API gateway supported the standard _CRUD_ operations.All operations are using POST method. The reason for using one method is to remove the hustle of double checking what method is being used.

Please note that all sample codes in frontend is using vue-web-core component.

## Create
`<api-resource>/create`
### Simple Create
To create a single entry, just send in param the data.
```javascript
let param = {
  email: 'john@yahoo.com',
  password: 'johnthedoer'
}

this.apiRequest('user/create', param, (response) => {
  console.log(response[data']) // the output is: {id: 1}
}, (erroResponse) => {
  // Error Handling here
})
```
### Create with child and/or children
A child is a child table with _Has One_ relation, and children is a child table with _Has Many_ relation. To create an entry with child or children table data, just structure the parameter as shown in the given example. _user_basic_information_ and _user_educational_backgrounds_ has equivalent table in the database. A child table uses singular name(_user_basic_information_), and children uses plural name(_user_educational_backgrounds_). Child table has a value of an object and Children table has a value of array of objects
```javascript
let param = {
  email: 'john@yahoo.com',
  password: 'johnthedoer',
  user_basic_information: {
    first_name: 'John',
    last_name: 'Doe'
  },
  user_educational_backgrounds: [{
    year_started: '2014',
    year_ended: '2019',
    school: 'University of San Carlos'
  }, {
    year_started: '2011',
    year_ended: '2013',
    school: 'University of the People'
  }]
}

this.apiRequest('user/create', param, (response) => {
  console.log(response[data']) 
  /* the output is: 
    {
      id: 1, 
      user_basic_information: {id: 1}, 
      user_educational_backgrounds:[{id: 1}, {id: 2}]
    }

  */
}, (erroResponse) => {
  // Error Handling here
})
```
## Retrieve
`<api-resource>/retrieve`
Retrieve API follows the concept of _what-you-want-is-what-you-get_. This simply means that you have to specify the data or database table columns you want to get. For example, if you want the username, and first name, then you can specify it in request parameter.

Retrieve Parameter has for request parameter options:
- Select - specify the data to be retrieved. The value can be recursive. This is required parameter
- Condition - specify the condition
- Sort - sort the result
- Limit - adds a limit in query
- Offset - adds an offset in the query. You can combine limit and offset to implement pagination


### Select
Select accepts an object of what data to retrieve. 
#### Simple Select
The sample parameter below is a simple retrieve parameter.
```javascript
let param = {
  0: 'username',
  1: 'email'
}
```
#### Select with child and/or children

```javascript
let param = {
  0: 'username',
  1: 'email',
  user_basic_information: {
    select: {
      0: 'first_name'
    }
  },
  user_educational_background: {
    select: {
      0: 'school'
    },
    sort: [{
      column: 'year_started',
      order: 'asc'
    }]
  }
}
```
The example above retrieves username, email, first name in user basic information and school in user_educational_background. If the table is a child, the return is an object, if its a children, the return is an array. Notice also that select accepts the same data as the parameter. Therefore you can sort, limit, offset and add condition in your _Select_ parameter.

### Condition
Condition Parameter accepts an array of condition. It accepts all basic condition operator such as =, <, >, and like. The default conditional clause is =.

The example below retrieve all the username where the email has "yahoo.com" and the last name is "Doe"

```javascript
let param = {
  select: {
    0: 'username'
  },
  condition: [{
    column: 'email',
    clause: 'like',
    value: '%yahoo.com%'
  }, {
    column: 'user_basic_information.last_name',
    value: 'doe'
  }]
}
```

## Update
`<api-resource>/update`
Updating entry is just the same as creating data except that you have to specify the id of the entry to be updated.

```javascript

let param = {
 id: 1
 userame: 'johndoe'
}
```

### Updating entry with child or children
To update a child, just specify the id
```javascript
let param = {
  user_basic_information: {
    id: 1,
    first_name: 'Johnny'
  }
}
```
To update a children, just add the id. To delete a children, add `delete:true` data. If you want to add more children entry, just add a data that has no id value.
```javascript
let param = {
  user_education_background: [{
    id: 1, // this will update the entry with id 1
    year_started: '2006'
  }, {
    id: 2, // this will delete the entry with id 2
    delete: true
  }, {
    year_started: '2007', // a new entry will be inserted
    year_ended: '20010',
    school: 'University of America'
  }]
}
```
## Update
`<api-resource>/delete`

To delete an entry, just send parameter id.

```javascript
let param = {
  id: 1
}
```