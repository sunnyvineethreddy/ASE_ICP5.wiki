                                   !!!!Advanced Software Engineering ICP 5 !!!!

Name: Vineeth Reddy Kottam

Class Id: 15

LabId: 7-1

Mail-id: vkpcw@mail.umkc.edu

Professor: Yug Yung Lee

**Source code snippets:**

Using Location services:

Used Location services to find the current location:

`locationManager = (LocationManager) getSystemService(LOCATION_SERVICE);
            System.out.println("locationManager"+locationManager);
            Location location = locationManager.getLastKnownLocation(LocationManager.GPS_PROVIDER);`

Using Geocoder:

In Geocoder we added our latitude and longitude to access the location.

`Geocoder geocoder = new Geocoder(getApplicationContext());
            try {
                List<Address> addresses =
                        geocoder.getFromLocation(latitude, longitude, 1);
                String result = addresses.get(0).getSubLocality() + ":";
                result += addresses.get(0).getLocality() + ":";
                result += addresses.get(0).getCountryCode();
                LatLng latLng = new LatLng(latitude, longitude);

                mMap.addMarker(new MarkerOptions().position(latLng).title(result));

                mMap.setMaxZoomPreference(20);
                mMap.moveCamera(CameraUpdateFactory.newLatLng(latLng));
            } catch (IOException e) {
                e.printStackTrace();
            }
`
Screen shots:

Showing the present location in the app:

![](https://github.com/sunnyvineethreddy/ASE_ICP5/blob/master/Documentation/Location.PNG)

Showing the main page:

![](https://github.com/sunnyvineethreddy/ASE_ICP5/blob/master/Documentation/Main%20Page.PNG)

Showing maps location:

![](https://github.com/sunnyvineethreddy/ASE_ICP5/blob/master/Documentation/Maps.PNG)
