* Forum page does not update after creating new sub-forum (11/16/20)
>  * Put on parameter async function that reloads the `OnParametersSetAsync`

* Forum page reloads the whole browser rather than refreshing the page on new thread creation
* Thread page reloads the whole browser rather than refreshing the page on new reply creation
* Profile pictures aren't loading correctly for replies after pagination update
* Delete reply isn't functioning correctly after pagination update

* time ago on replies isn't functioning correctly after pagination update (12/1/2020)
>  * Make sure to call `OnAfterRender` aysnc function to reinitialize the jquery timeago. Boolean value needs to be set accordingly.

* Minor bug with routing for forum creation on home page

* Profile pictures were rendering the incorrect picture when an update happened like delete or comment added (12/1/2020)
>  * With unit testing, found I needed to refresh the content on parameter async too. 