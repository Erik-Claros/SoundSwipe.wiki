
***
# Spotify Card System

***
## What to know?
One of the most important things to know about the current card system is that there is a bunch of functionality that happens simultaneously.
* Services
* Models
* Track Component
* Dashboard Component

Each item in the list plays a crucial role in making the entire card system work. We'll first start with the service.

## Services
There are currently two types of services: 
* TrackService
* ArtistService

The purpose of the track service is to grab both track information and a preview track. The SoundController does the heavy lifting by retrieving all the information for the SoundApp but it doesn't connect both applications. Both services ask for a request for access and take in the information after being accepted.

### ArtistService

ArtistService focuses on grabbing information based on an Artist when given a name. This service calls sends a request to the ArtistAPI endpoint to retrieve that information. Once that information is retrieved it is stored in a Model for further usage. The same idea applies to the TrackService.

### TrackService

The TrackService sends out the request to both "getTrack" and "getTrackPreview" endpoints. The issue that you will notice when making this call is that retrieving the information takes a bit of time. This issue stems from the retrieval query. To sum this up short, the retrieval query makes a call out to Spotify's API and searches through a given list of genres for songs. When this search is made, it snifts through thousands of songs and grabs all songs that contain a preview URL. The reason why it is slow is that the search for a preview URL is very expensive. Once the information is grabbed, all the information is stored in corresponding models that match the criteria from the controller and utilized in other components. Another key important thing to notice is the "cachedTrackIds" list. This list stores all the IDs locally so the call isn't made multiple times. This helps with reducing the complexity time in getting a new song to listen to.


## Models

There are three different models added to the SoundApp. Those two models are:
* preview-track.model
* track.model
* artistModel.ts

Each model represents the data types that are being stored from the service calls. All of the models are being used within the "TrackComponent.ts" file which allows complete access to all retrieved data. The only important thing to note is that these files are required to be imported if you want to utilize the data retrieved from those two service requests.

## Track Component
