# Detailed instructions about the project

## User Role and user to user relations:

alice/alice: is a general user, who can follow and unfollow other musicians and critics on the followee's detail page, and is able to see following users on the home page.

bob/bob: is a musician, who can follow and unfollow other musicians and be followed by general users, critics, and publishers on the followee's detail page, and is able to see followers on the home page.

charlie/charlie: is a critic, who can follow and unfollow other musicians and critics and be followed by general users and critics on the followee's detail page, and is able to see following users and followers on the homepage.

dan/dan: is a publisher, who can follow and unfollow other musicians on the followee's detail page, and is able to see following musicians on the homepage.

* User can see visit a musician or critic's detail page by clicking the name of the corresponding musician or critic on the explore page. The explore page can be entered by hitting the bottom right button on the homepage.

## User to domain object relations

A general user can create and modify playlists on his homepage.

A musician can upload and modify songs, accept or reject transactions on his home page by switch the left panel to different modes.

A critic can write reviews on a song's detail page and modify reviews on his homepage.

A publisher can offer transactions on a song's detail page and cancel transactions on his homepage.

## Domain object to domain object relations

A Song can be added into a playlist on its detail page by a general user. By clicking the playlist's name on the homepage, detailed content of the playlist will be shown and click the name of a song can it be played(music play function is only available to the songs uploaded by the musician, clicking the name of songs come from third party API will lead the user to another website).

A review can be appended to a song on the song's detail page by a critic.

A transaction can be created involving a song on the song's detail page by a publisher.

* User can visit a song's detail page by clicking the name of the song on the explore page.

## Searching a third party API and display summary results

A publisher can click the "search" button on the left menu. In this page, the publisher can type the content he wants to search a third party API. 

## Interaction with third-party API contents

A publisher can click on the song's name to see detailed information about the song and can click the download button on the left of the name of the song to add the song to our local database. All user can see the added songs on the explore page.

# Youtube Video:
[Project Introduction](https://www.youtube.com/watch?v=-QMCZLF8p3c&feature=youtu.be)