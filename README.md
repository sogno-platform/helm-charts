# helm-charts

Disclaimer: The Charts `file-service` and in consequence `dpsim` make use of MinIO distributed storage. MinIO(R) is a registered trademark of the MinIO Inc. in the US and other countries. SOGNO is not affiliated, associated, authorized, endorsed by, or in any way officially connected with MinIO Inc. MinIO(R) is licensed under GNU AGPL v3.0. This may have consequence for the in-production deployment of these services as AGPL includes this kind of usage. This storage will likely be replaced with one that has a less strict license in the future. 
The Helm chart of Minio has been removed from this repository as of 22.12.2026, while the dependency remains. To install this chart it might be necessary to pull the  rebuild the dependencies.
To do that pull both the main and fileservice chart and rebuild their dependencies as follows (as example for dpsim):
```
helm pull Sogno/dpsim --untar
helm pull Sogno/fileservice --untar
cd fileservice
helm dependency build
cd ../dpsim
helm dependency build
helm install Sogno/dpsim .
```
