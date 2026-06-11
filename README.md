# Lab9 - Distributed Object Storage and Fault Tolerance Testing

This project automates the MinIO distributed object storage experiment.

It deploys a four-directory MinIO cluster, uploads a 20 MB object, records backend storage fragments, deletes one storage directory to simulate disk failure, restarts the cluster, and verifies that the object remains readable.
