Welcome to the FraudDetectionsuingvLLM wiki!
**Architecture**

I have a system wherein we intend to ingest data .
The data is bought into the system from UI/Client.
we have a provision to have multiple clients as mobile, rest API, UI etc
The data here refer to the request payload that a customer sends as bank transaction.
As first layer;
I intend to add a layer or flask API that exposes a AI service which runs the fraud detection using xgBoost model.
This api call is to go through vLLM inference engine.
As second layer;
We will add a service that will draw the lineage for the attributes in payload.
This will check for the metadata change across all services that comes into play and checkd for if 
any anaomaly or suspect of manipulation comes into the flow,
This should work as  fine grained level of check for fraud detection in the flow.


