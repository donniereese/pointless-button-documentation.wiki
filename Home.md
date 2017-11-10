# Pointless Button Service

## Getting Started
1. ...
2. ...
3. ...
4. ...
[Quick Start](https://github.com/donniereese/pointless-button/wiki/Getting-Started)

Pointless Button is a service for creating pointless buttons, switches, toggles or sliders and giving them context so that others can interact with them however you see fit.

## Table of Contents
1. Pointless Service User-Facing Interfaces
    + Pointless API
    + Pointless Website
    + Pointless App
2. Fundamental Flow
    + An event is sent from an Origin to the API server
    + The API Server receives the event
    + The event is verified by the API Server
    + The event is passed to the Event Handler
        + The Event Handler fetches the Event Target
        + If the Event Target doesn't exist
            + Send to Logging manager
            + Return error to Origin
        + If the Event Target does exist
            + Match Run through Event Target conditions
            + Trigger result
            + If Event Target allows for feedback
                + Compose Feedback Object with available feedback
            + Else send Basic Feedback Object with Resulting State of Event Target
        
