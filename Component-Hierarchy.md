# React Component Hierarchy

## Functional Component Hierarchy

* `Root`
    * `App`
        * `NavBar`
        * `MainPage`
        * `Footer`

## NavBar

* `NavBar`
    * Components:
        * `SessionButtonsContainer` + `SessionButtons`
            * state: `session`

**Note:** All other components are rendered inside of `MainPage.`

## Tracks

* `UserProfileContainer` + `UserProfile`
    * Route: `/#/:username`
    * State: `users`, `tracks`
    * Components:
        * `UserProfileStats`
            * State: `users[:id]`
        * `UserProfileTracks`
            * State: `users[:id].track_ids`
        * `UserProfileTrackItems` 
            * State: `users[:id]`

* `TrackContainer` 
    * Route: `/#/:username/:track_id`
    * State: `tracks`
    * Components:
        * `TrackStats`
            * State: `tracks[:id]`
        * `CommentForm`
            * State: `errors.comments`
        * `CommentListBox`
            * State: `tracks[:id].comment_ids`
        * `Comment Items`
            * state: `comments[:id]`

* `TrackFormContainer` + `TrackForm`
    * Route: `/#/upload`
    * State: `errors.trackForm`
        
## Search

* `SearchContainer`
    * Route: `/#/search`
    * State: `search_results`
    * Components: 
        * `SearchIndex`
            * State: `search_results`
        * `SearchResultItem`
            * State: `search_results`

## Session 

* `SessionFormContainer` + `SessionForm`
    * Routes: `/#/login` and `/#/signup`
    * State: `errors.login`
