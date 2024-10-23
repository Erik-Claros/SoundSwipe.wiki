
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

Each model represents the data types being stored from the service calls. All of the models are used within the "TrackComponent.ts" file, which allows complete access to all retrieved data. The only important thing to note is that these files must be imported if you want to utilize the data retrieved from those two service requests.

## Track Component
The track component is the most important thing for the SoundApp currently. The track component is responsible for formatting the data, making the card, randomly choosing a song, and feeding information to its destinations. What to notice in the variety of methods in the track component uses an ID. The ID is incredibly important because this is the ID of the song used to send off to the backend. Without this ID we wouldn't be able to retrieve or send information. The ID is extracted randomly from the tracks list which is the cache stored list on the TrackService, and should be used to create/modify components. For future reference, once we implement a friend system, the method of sending a song to someone should be done via the ID and nothing else. Given the methods in these files, we can invoke the methods to retrieve information elsewhere in the SoundApp. Our communication is already expensive and is important to remember that the fewer calls made to the API the better. Another really important thing to notice from this component is that it carries the wallpaper needed to display on the dashboard component. The images used for the wallpaper are links that are stored in a list, we retrieve the first index because that is a full-size image of the song. 

## Dashboard Component
A ton of modifications have been made to this component. The most important modification made is that this is no longer a non-stand-alone component. What this means is that it has pipelines connected to it which it depends information on. This is what our Track Component is for. We are feeding in the information to the Dashboard because we want to minimize the amount of logic that is happening there. Anytime we implement a feature and want to add it to the dashboard, it would be wise to remember that the dashboard is going to be dedicated to primarily displaying and retrieving. 

## 