# Business Weather API - Postman Task

## Files
- `Business_Weather_API_Postman_Collection.json` — import this collection into Postman.
- `Open_Meteo_Environment.json` — optional environment variables.

## Run the collection
1. Open Postman (desktop or web) and sign in.
2. Select **Import** and import the collection JSON.
3. Optionally import the environment JSON and select it.
4. Open the collection and run requests in order:
   - 01 - Search City (Geocoding)
   - 02 - Get Current Weather
   - 03 - Get 7-Day Forecast
5. Change the `city` collection/environment variable to another city if desired.
6. Confirm each request returns HTTP 200 and that the Postman test results pass.
7. For each request, inspect the actual response. Save a response example in Postman (Save response > Save as example) if you want the collection to include captured response examples. Do not use made-up sample values.
8. Click the collection's **Share** option and publish/share the collection. Copy the generated public link.

## What is documented
Each request has a description explaining its purpose, method, endpoint, parameters, authentication/body requirements, expected response fields, and business use. Automated tests validate status codes and key response fields.

## API references
- Forecast API: https://open-meteo.com/en/docs
- Geocoding API: https://open-meteo.com/en/docs/geocoding-api

## Important
Open-Meteo's free hosted API is intended for non-commercial use. Check its current terms and licensing before using it in a commercial business product. This internship exercise is a demonstration/testing use.
