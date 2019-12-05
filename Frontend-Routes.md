## Frontend Routes
As a single page app, the components tree is:
* `Root`
    * `App`
        * `NavBar`
        * the main component
        * `Footer`
`App` will define these routes, and render corresponding components in the main component.
* `/`
    * `HomeFeed`
        * `HomeFeedPhotoItem`
* `/login`
    * `SessionForm`
* `/signup`
    * `SessionForm`
* `/popular, /fresh`
    * `PhotoIndex`
        * `PhotoIndexItem`
* `/galleries`
    * `GalleryIndex`
        * `GalleryIndexItem`
* `/:username`
    * `UserData`
    * `PhotoIndex`
        * `PhotoIndexItem`
* `/:username/galleries`
    * `UserData`
    * `GalleryIndex`
        * `GalleryIndexItem`
* `/:username/galleries/:gallery_id`
    * `PhotoIndex`
        * `PhotoIndexItem`
* `/photo/new`
    * `PhotoUploadForm`
* `/photo/:photo_id`
    * `PhotoShow`