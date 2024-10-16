
***

# Spotify API

***

## What is the Spotify Controller?
So currently as it stands the SoundController is dedicated to retrieving information on artists and album information.
The SoundController consists of three important items: SpotifyClient.cs, SpotifyController.cs, and Program.cs. 

## What is the purpose of Program.cs
The purpose of Program.cs is to contain all the important information for running the SoundController. Its purpose is to find all sub-controllers in the SoundController and run them all. SoundClient and SoundController are subset controllers. Their purpose will be discussed later in this documentation. Program.cs is also responsible for setting up swagger. The purpose of Swagger is to visualize all the endpoints created by the subset controllers. To access Swagger, run the SoundController using "dotnet run" and click on the link displayed. Once you click on the link you want to add "/swagger" at the end. This will go ahead and redirect you to an online web interface with all of the endpoints. Here you can test each endpoint. The only time we should be touching this file is when we create a new sub-controller in the SoundController file. Currently, it should detect it but just in case it doesn't you can add the call to the file.

## What is the purpose of SoundClient.cs?
The purpose of the SoundClient is to deal with accessing the online Spotify API. Spotify has a key rotation system that is the access code to utilize their back-end system. 