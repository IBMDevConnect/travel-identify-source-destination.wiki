Build a custom model and help Watson Assistant to identify correct Source and Destination in user queries.

Blog- https://dzone.com/articles/identify-location-entities-accurately-in-chatbot

**Problem Statement:** I need to book a flight to Bangalore from Chennai.

When a user is interacting with chatbot for booking his journey(maybe flight/train/bus), the chatbot can identify source and destination correctly if user query mentions source location as first and destination location as second. For e.g.

Book me a flight from Chennai to Bangalore. 
Here, chatbot identifies Chennai as Source location as location occurs first in the user query. Bangalore is identified as the destination. Bangalore has the second occurrence of location in the query.

Instead, if the user enters a query like

Book me a flight to Bangalore from Chennai. 

Here, chatbot considers the first occurrence of location as the source, so interprets Bangalore as the source location instead of Destination.

**Author: Rajesh Gudikoti && Riya Mary Roy**
