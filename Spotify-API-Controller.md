
***

# Spotify API

***

## What is the Spotify Controller?
So currently as it stands the SoundController is dedicated to retrieving information on artists and album information.
The SoundController consists of three important items: SpotifyClient.cs, SpotifyController.cs, and Program.cs. 

## What is the purpose of Program.cs
The purpose of Program.cs is to contain all the important information for running the SoundController. Its purpose is to find all sub-controllers in the SoundController and run them all. SoundClient and SoundController are subset controllers. Their purpose will be discussed later in this documentation. Program.cs is also responsible for setting up swagger. The purpose of Swagger is to visualize all the endpoints created by the subset controllers. To access Swagger, run the SoundController using "dotnet run" and click on the link displayed. Once you click on the link you want to add "/swagger" at the end. This will redirect you to an online web interface with all of the endpoints. Here you can test each endpoint. The only time we should be touching this file is when we create a new sub-controller in the SoundController file. Currently, it should detect it, but if it doesn't, you can add the call to the file.

## What is the purpose of SoundClient.cs?
The SoundClient's purpose is to access the Spotify API online. Spotify has a key rotation system that provides the access code to utilize its back-end system. What I have created in our backend is a system that will retrieve the latest token anytime a method is invoked. The other purpose of SoundClient is to act as the body for the REST API. Each method takes in a bearer token that allows Authorization and queries the information needed. All of the code is heavily inspired by what Spotify's site has (https://developer.spotify.com/documentation/web-api). This file is the file that retrieves the information that's requested by the SoundController.cs.

## What is the purpose of SoundController.cs?
The main purpose of the SoundController.cs is to host the different types of HTTP methods needed to either retrieve or send data. Each method contains a heading "[HttpGet]" which is the indicator that this is a get method. Within its header, there is information provided like "/Spotify/getArtist" which is the link's route that is used to retrieve the information provided. In these methods, it contains a body that is invoking a function within the SoudnClient.cs. Each method will either have a parameter or not, it depends on what information is being requested. The method will invoke that function to retrieve the information and display it. There is a case that is utilized to retrieve bad requests for any potential errors.