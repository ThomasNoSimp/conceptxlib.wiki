---

# conceptxlib - Student Data Management Library for Lua

**conceptxlib** is a Lua library designed to manage and retrieve student records efficiently. It provides functions that allow users to interact with a dataset of student information, facilitating tasks such as fetching all students, retrieving students by ID, and searching for students by name.

## Features

- **Fetch All Students**: Retrieve the complete list of student records.
- **Fetch by ID**: Retrieve student information based on a unique identifier.
- **Fetch by Name**: Retrieve student information based on the student's name.

## Installation

To use **conceptxlib**, you can install it via [LuaRocks](https://luarocks.org/):

```bash
luarocks install conceptxlib
```

## Usage

### Fetch All Students

```lua
local conceptxlib = require("conceptxlib")

local all_students = conceptxlib.fetch()
for _, student in ipairs(all_students) do
    print(student.name, student.age, student.class, student.method)
end
```

### Fetch by ID

```lua
local conceptxlib = require("conceptxlib")

local student_by_id = conceptxlib.fetchByID(1)
for _, student in ipairs(student_by_id) do
    print(student.name, student.age, student.class, student.method)
end
```

### Fetch by Name

```lua
local conceptxlib = require("conceptxlib")

local students_by_name = conceptxlib.fetchByName("Eaint Thiri San")
for _, student in ipairs(students_by_name) do
    print(student.name, student.age, student.class, student.method)
end
```

## API Reference

### `conceptxlib.fetch()`

Fetches the complete list of student data.

Returns:
- `table`: A table containing all student data.

### `conceptxlib.fetchByID(id)`

Fetches student data by ID.

Parameters:
- `id` (`number`): The ID of the student to fetch.

Returns:
- `table`: A table containing student data matching the ID.

### `conceptxlib.fetchByName(name)`

Fetches student data by name.

Parameters:
- `name` (`string`): The name of the student to fetch.

Returns:
- `table`: A table containing student data matching the name.

## License

This library is licensed under the MIT License. See [LICENSE](https://github.com/ThomasNoSimp/conceptxlib/blob/master/LICENSE) for more information.

## Contributing

Contributions are welcome! Please fork this repository and submit a pull request with your improvements.

## Support

For any questions, issues, or feature requests, please [open an issue](https://github.com/ThomasNoSimp/conceptxlib/issues) on GitHub.

---