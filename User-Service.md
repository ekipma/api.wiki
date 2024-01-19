Methods

### SendOtp

Users can request otp for a phone number.

### VerifyOtp

Validates the otp code related to a phone number. if valid then returns a `otp token` which can be used for register.

### RegisterUser

Register a user using `otp token` and user info: `password`, `name`, `referrer`, and `email`.

### LoginUser

Login with `phone number` and `password`.

### UpdateUser

Only update `name`, `email`, and `visibility`.
