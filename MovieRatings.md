## *POST* `:/movieRatings`
Create a MovieRating it requires the following data
- comment
- ratingValue
- movie (URI Format) e.g. /movies/1

## *PATCH* `:/movieRatings/:id`
Update a movie rating it can take the following data
- comment
- ratingValue
- movie (URI Format) e.g. /movies/1

## *DELETE* `:/movieRatings/:id`
Delete a movie rating