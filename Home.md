package gr.myapp.app;

import android.os.Bundle;

import com.couchbase.lite.CouchbaseLiteException;
import com.couchbase.lite.Database;
import com.couchbase.lite.Document;
import com.couchbase.lite.Emitter;
import com.couchbase.lite.LiveQuery;
import com.couchbase.lite.Manager;
import com.couchbase.lite.Mapper;
import com.couchbase.lite.Query;
import com.couchbase.lite.QueryEnumerator;
import com.couchbase.lite.QueryRow;
import com.couchbase.lite.android.AndroidContext;
import com.couchbase.lite.replicator.Replication;
import com.couchbase.lite.util.Log;
import com.google.android.gms.maps.CameraUpdateFactory;
import com.google.android.gms.maps.GoogleMap;
import com.google.android.gms.maps.OnMapReadyCallback;
import com.google.android.gms.maps.SupportMapFragment;
import com.google.android.gms.maps.UiSettings;
import com.google.android.gms.maps.model.CameraPosition;
import com.google.android.gms.maps.model.LatLng;
import com.google.android.gms.maps.model.Marker;
import com.google.android.gms.maps.model.MarkerOptions;
import com.google.android.gms.maps.model.PolylineOptions;
import com.google.gson.Gson;
import com.google.maps.DirectionsApi;
import com.google.maps.GeoApiContext;
import com.google.maps.android.PolyUtil;
import com.google.maps.errors.ApiException;
import com.google.maps.model.DirectionsResult;
import com.google.maps.model.DirectionsRoute;
import com.google.maps.model.TravelMode;

import android.support.v7.app.AppCompatActivity;

import org.joda.time.DateTime;

import java.io.IOException;
import java.net.MalformedURLException;
import java.net.URL;
import java.text.SimpleDateFormat;
import java.util.ArrayList;
import java.util.Calendar;
import java.util.GregorianCalendar;
import java.util.HashMap;
import java.util.Iterator;
import java.util.List;
import java.util.Map;
import java.util.UUID;
import java.util.concurrent.TimeUnit;

public class MapsActivity extends AppCompatActivity
        implements OnMapReadyCallback {

    final String dbname = "myapp";
    private Manager manager;
    private Database database;
    private com.couchbase.lite.View viewItemsByDate;
    private LiveQuery liveQuery;
    Poi mPoi;
    private static final String SYNC_URL = "someurl";
    private static final String TAG = "MapsActivity";
    GoogleMap googleMap;
    private String docId = "123";

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        // Retrieve the content view that renders the map.
        setContentView(R.layout.activity_maps);

        // Get the SupportMapFragment and request notification
        // when the map is ready to be used.
        SupportMapFragment mapFragment = (SupportMapFragment) getSupportFragmentManager()
                .findFragmentById(R.id.map);
        mapFragment.getMapAsync(this);

        createManager();
        createCouchdb();
        createDocument(docId);

        Document retrievedDocument = retrieveDocument(docId);
        updateDocument(retrievedDocument);
        deleteDocument(retrievedDocument);

        // Create replicators to push & pull changes to & from Sync Gateway.
        URL url = null;
        try {
            url = new URL(SYNC_URL);
        } catch (MalformedURLException e) {
            e.printStackTrace();
        }

        Replication push = database.createPushReplication(url);
        Replication pull = database.createPullReplication(url);
        push.setContinuous(true);
        pull.setContinuous(true);

        // Start replicators
        push.start();
        pull.start();

        // retrievePoi(manager, database, docId);

    }

    public void createManager() {
        try {
            manager = new Manager(new AndroidContext(getApplicationContext()), Manager.DEFAULT_OPTIONS);
        } catch (IOException e) {
            return;
        }
    }

    public void createCouchdb() {
        try {
            database = manager.getDatabase(dbname);
        } catch (CouchbaseLiteException e) {
            return;
        }
    }

    public void createDocument(String docId) {
        // create some dummy data
        SimpleDateFormat dateFormatter = new SimpleDateFormat("yyyy-MM-dd'T'HH:mm:ss");
        Calendar calendar = GregorianCalendar.getInstance();
        String currentTimeString = dateFormatter.format(calendar.getTime());
        Poi poi = new Poi("title", 120, 120, "category","order" );

        // put those dummy data together
        Map<String, Object> docContent = new HashMap<String, Object>();
        docContent.put("message", "Hey Couchbase Lite");
        docContent.put("creationDate", currentTimeString);
        docContent.put("poi", poi);

        // create an empty document, add content and write it to the couchDb
        Document document = new Document(database, docId);
        try {
            document.putProperties(docContent);
        } catch (CouchbaseLiteException e) {
        }
    }

    public Document retrieveDocument(String docId) {
        Document retrievedDocument = database.getDocument(docId);
        return retrievedDocument;
    }


    public void updateDocument(Document doc) {
        Map<String, Object> updatedProperties = new HashMap<String, Object>();
        updatedProperties.putAll(doc.getProperties());
        updatedProperties.put ("message", "We're having a heat wave!");
        updatedProperties.put ("temperature", "95");

        try {
            doc.putProperties(updatedProperties);
        } catch (CouchbaseLiteException e) {
        }
    }



    private void retrievePoi(Manager manager, Database couchDb, String docId) {
        Document retrievedDocument = couchDb.getDocument(docId); // Retrieve the document by id
        Object poiObj = retrievedDocument.getProperties().get("poi");
        Gson gson = new Gson();
        String jsonString = gson.toJson(poiObj, Map.class); //Convert the object to json string using Gson
        Poi poi = gson.fromJson(jsonString, Poi.class); //convert the json string to Poi object
        Log.i("getPoiFromDocument", "jsonString>>>" + jsonString);
        Log.i("getPoiFromDocument", "poi>>>" + poi.getTitle());
        Log.i("getPoiFromDocument", "longitude>>>" + poi.getLongitude());
        Log.i("getPoiFromDocument", "latitude>>>" + poi.getLatitude());
        Log.i("getPoiFromDocument", "category>>>" + poi.getCategory());
        Log.i("getPoiFromDocument", "order>>>" + poi.getOrder());

    }


        @Override
        public void onMapReady (GoogleMap googleMap){
            // Add a marker in Sydney, Australia,
            // and move the map's camera to the same location.
            LatLng sydney = new LatLng(-33.852, 151.211);
            googleMap.addMarker(new MarkerOptions().position(sydney)
                    .title("Marker in Sydney"));

            LatLng athens = new LatLng(37.97945, 23.71622);
            googleMap.addMarker(new MarkerOptions().position(athens)
                    .title("Athens"));
            googleMap.moveCamera(CameraUpdateFactory.newLatLng(athens));
            googleMap.animateCamera(CameraUpdateFactory.zoomTo(15.0f));

            ArrayList<Poi> mPoi = new ArrayList<Poi>();
            mPoi.add(new Poi("city", 21.22, 22.33, "category1", "order1"));
            mPoi.add(new Poi("city", 22.33, 22.33, "category2", "order2"));

            for (int i = 0; i < mPoi.size(); i++) {

                final LatLng name = new LatLng(mPoi.get(i).getLatitude(), mPoi.get(i).getLongitude());
                Marker marker = googleMap.addMarker(new MarkerOptions()
                        .position(name)
                        .snippet(name + " is cool")
                );
            }

        }

    public void deleteDocument(Document doc) {
        try {
            doc.delete();
        } catch (CouchbaseLiteException e) {
        }
    }
    }
