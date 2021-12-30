## *GET* `:/directors`
Get a list of all directors

## *GET* `:/directors/:id`
Get a director based on its id

## *GET* `:/directors/search/findByEmail?email=<email>`
Find a director that uses this email

## *POST* `:/directors`
Create a Director it requires the following data
- firstName
- lastName
- email

## *PATCH* `:/directors/:id`
Update a director it can take the following data
- firstName
- lastName
- email

## *DELETE* `:/directors/:id`
Delete a director