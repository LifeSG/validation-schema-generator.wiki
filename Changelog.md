# v1.3.15
## 🐞 Bug fixes
- Added safeguards around regex-based validation to bound worst-case input handling
- Improved error handling for malformed or unexpected input during validation
- Optimised an inefficient validation check for large inputs
- Added limits to prevent excessive resource usage during file/image validation
- Added bounds on recursive schema processing

# v1.3.14
## 🎉 New features
- Conditional validation support for `date-range-field`
- New `htmlSafe` validation rule
- New `decimal` validation for `numeric-field`

# v1.3.13
## 🎉 New features
- `matches` validation validates file names in `image-upload`
- `unique` validation to prevent duplicate values in child fields of `array-field`

# v1.3.12
## 🎉 New features
- Add `strictFileExt` validation for file-upload to check that uploaded filenames have extensions matching accepted fileTypes in `fileType` validation
- [WARNING] remove auto addition of 'JPEG' in default `fileType` errorMessage if `JPG` is included in args


# v1.3.11
## 🎉 New features
- New whitespace validation rule to replace `noWhitespaceOnly` rule and comes with `noLeadingOrTrailingWhitespace` option
- Note: `noWhitespaceOnly` rule is deprecated

# v1.3.10
## 🎉 New features
- Add `noWhitespaceOnly` validation rule to enforce that string inputs contain at least one character other than whitespace

## 🐞 Bug fixes
- Fix rules `min`, `max`, `lessThan`, and `moreThan` to work for non-positive cases

# v1.3.9
## 🐞 Bug fixes
- Fixed occasion invalid async validation in `array-field` with `showIf`
- Allow empty string to pass for `matches` rule

# v1.3.8
## 🐞 Bug fixes
- Update `array-field` typing to include all schema types
- `file-upload`'s `fileUrl` is no longer mandatory
- Missing children in submitted values no longer cause an unhandled error 

# v1.3.7
## 🐞 Bug fixes
- contact-field's defaultValue now accepts phone numbers without spacing


# v1.3.6
## 🐞 Bug fixes
- `date-range-field` skip non-required validations if value is empty / incomplete
- Apply required rule check only if flag is true in `date-range-field` and `histogram-slider` 


# v1.3.5
## 🐞 Bug fixes
- Skip `uinfin` and `uen` validation if empty

# v1.3.4
## 🎉 New features
- New `uen` validation

## 🐞 Bug fixes
- Fix validation failure when rule is not available on Yup schema

# v1.3.3
## 🎉 New features
- Ability to set `hidden-field` value from schema to make the field uneditable
- New `notMatches` rule to validate if value does not match a given regex
- New `notEqualsField` rule to validate if value does not equal another field

## 🐞 Bug fixes
- `array-field`: use referenceKey instead of uiType to match Frontend Engine
- Ensure `beyondDays` conditional rendering rule is applied

# v1.3.2
## 🎉 New features
- Add `inclusive` flag for `withinDays` validation and conditional rendering rule

## 🐞 Bug fixes
- Fix validation and conditional rendering failing for the last date in `withinDays`
- Exclude past/future dates for `beyondDays`

# v1.3.1
## 🎉 New features
- New `withinDays` and `beyondDays` validation for `date-field`
- New `withinDays` and `beyondDays` conditional rendering conditions

## 🐞 Bug fixes
- `file-upload` no longer erroneously reject non-image file type when the file type is specified in the validation

# v1.3.0
## 🎉 New features
- Support for new components
  - `array-field`
  - `hidden-field`

# v1.2.0

## 🎉 New features
- Support for new components
  - `accordion`
  - `e-signature-field`
  - `range-select`

# v1.1.2

## 🎉 New features
- New `shown` conditional rendering rule

# v1.1.1

## 🐞 Bug fixes
- Validation is no longer applied to conditionally hidden nested options in checkbox and radio fields
- Support for conditional rendering based on switch field

# v1.1.0

## 🎉 New features
- Newly supported uiType
  - `file-upload`
  - `histogram-slider`
  - `slider`
  - `masked-field`
- Nested conditional validation

## 🐞 Bug fixes
- Conditional validation no longer throws cyclic dependency error in fields that refer to each other

# v1.0.0

## 🎉 New features
- Newly supported uiType
  - `date-range-field`
  - `divider`
  - `grid`
  - `nested-multi-select`

## 🐞 Bug fixes
- Validation schema is no longer retained for deeply nested conditionally hidden fields
- Skip contact field international validation if it is not specified

# v1.0.0-alpha.6

## 🎉 New features
-  New `excludedDates` rule for date field

# v1.0.0-alpha.5

## 🎉 New features
- `equalsField` rule
- Support for image-upload field
- Support for switch field
- New `overrides` key as a dedicated key to apply field schema properties on-the-fly over the schema without modifying `sections`

# v1.0.0-alpha.4

## 🎉 New features
- Support for unit number field
- Support for reset button
- Contact number
  - Updated Singapore contact number validation
  - Ability to validate based on specific country


# v1.0.0-alpha.3

## 🎉 New features
- Revamped JSON schema
- Fields hidden via conditional rendering will have their validation schema removed
- Schema now rejects value of fields not specified in schema / conditionally hidden with a validation error

## 🐞 Bug fixes
- Fixed bug with not generating validation schema from nested fields

# v1.0.0-alpha.2

## 🎉 New features

- Added support for min and max date validation to date field

## 🐞 Bug fixes
- Removed duplicated email format error message
- Updated chips textarea id to `{chips id}-textarea`

# v1.0.0-alpha.1

## 🎉 New features

- Release of the Validation Schema Generator in our Github repo