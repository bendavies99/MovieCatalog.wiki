## *GET* `:/movies`
Get a list of all movies

## *GET* `:/movies/:id`
Get a movie based on its id

## *GET* `:/movies/search/findByDirectorEmail?email=<email>`
Find all the movies that are under a director's email

## *GET* `:/movies/search/findByDirectorId?id=<id>`
Find all the movies that are under a director's id

## *GET* `:/movies/search/findByDirectorName?firstName=<firstName>&lastName=<lastName>`
Find all the movies that are under a director's name

## *GET* `:/movies/search/findIfRatingIsAbove?amount=<amount>`
Find all the movies that are above a certain average rating the amount can be a floating-point number

## *POST* `:/movies`
Create a Movie it requires the following data
- title
- director (URI Format) e.g. /directors/1

## *PATCH* `:/movies/:id`
Update a movie it can take the following data
- title
- director (URI Format) e.g. /directors/1

## *DELETE* `:/movies/:id`
Delete a movie


 