## Custom types

### `CLV_BOOL`
- Standard boolean type.
- Possible values: `TRUE`, `FALSE`.

### `CLV_STRING`
- `typedef` for `const char*`.
- Immutable string type.

### `uint`
- `typedef` for `unsigned int`.

## Setup functions

### `SETUP`
- Allocates a string (`testLabel`) for `TEST_LABEL()` to work, along with adding a fancy upper border.
### `TEARDOWN`
- Deallocates `testLabel` and adds a fancy lower border.
- This macro includes a `return 0;` line, so you no longer have to write that.

## Helper functions

### `TEST_LABEL(CLV_STRING label)`
- Labels the next test using `label`.
- Gets consumed after every assert, and will overwrite an unused label.

## Assertions

> Tests are numbered based on their order of occurrence.

### `ASSERT(CLV_BOOL condition)`
- Can also be called as `ASSERT_TRUE(condition)`.
- Creates a test that passes if the `condition` is true.
### `ASSERT_FALSE(CLV_BOOL condition)`
- An explicit way of writing `ASSERT(!condition)`
### `ASSERT_STRING_EQUAL(CLV_STRING string1, CLV_STRING string2)`
- Creates a test that passes if two strings are equal.
### `ASSERT_<type>_ARRAY_EQUAL(uint size, <type> *array1, <type> *array2)`
- Compares two arrays and passes if all elements are the same.
- `<type>` can be replaced by most primitive C types that do not include a space (no `long long` and `unsigned long int`)
    - `uint` works.
- Example invocation: `ASSERT_int_ARRAY_EQUAL(5, nums1, nums2);` 
### `ASSERT_<type>_ARRAY_EACH_EQUAL(uint size, <type> target, <type> *array2)`
- Compares each element of an array and passes if they're all equal to `target`.
- `<type>` can be replaced by most primitive C types that do not include a space (no `long long` and `unsigned long int`)
    - `uint` works.
- Example invocation: `ASSERT_int_ARRAY_EQUAL(5, 3, threes);`  