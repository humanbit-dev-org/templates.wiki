### `docker-compose.yml`
-   [ ] Research services and containers naming conventions to avoid image names
    like `very-long-project-name-very-long-project-name-app`<br>
    Could names across projects be simplified/unified?

### `Dockerfile`
-   [ ] Research the viability of creating images with services (like `SASS_VERSION`) updated to their latest version

### `.env`
-   [ ] Check if comment is removed from `APP_KEY` upon running `php artisan key:generate`
-   [ ] Find a better email service
-   [x] Check if running `php artisan migrate:fresh:safe --p="<APP_NAME>"` works if `APP_NAME` value is between quotes
-   [ ] Check clarity of "VERSION" comments and Stripe value placeholder

### `.env.local`
-   [ ] Check clarity of Stripe value placeholder

### `.gitignore`
-   [ ] Finish merging both files into one, refactor it, and place it on root