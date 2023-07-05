<p>Consider the situation of someone who needs to monitor their blood pressure and heart rate data.
Make a simple, attractive, intuitive, Android mobile app to track this data. Let us call this app:
CardiacRecorder.
</p>

Specifically, each measurement has the following fields:

<li>date measured (presented in dd-mm-yyyy format)</li>
<li>time measured (presented in hh:mm format)</li>
<li>systolic pressure in mm Hg (non-negative integer)</li>
<li>diastolic pressure in mm Hg (non-negative integer)</li>
<li> heart rate in beats per minute (non-negative integer)</li>
<li> comment (textual, up to 20 characters)</li>
</br>
</br>
</br>


Only the comment field may be left blank for a measurement.


The app should allow the user to:
<li> show a list of measurements</li>
<li> add a new measurement (which always appends to the bottom end of the list)</li>
<li> view and edit the details of an existing measurement</li>
<li> delete a measurement</li>
<li> see unusual blood pressures highlighted or flagged.</li>
</br>

<p>Normal pressures are systolic between 90 and 140 and diastolic between 60 and 90.The list need not show all the information for a measurement if space is limited. </p>
<p>Minimally, each record
in the list should show the date, systolic pressure, diastolic pressure, and heart rate.</p>
<p>The app must assist the user in proper data entry. For example, use appropriate user interface
controls to enforce particular data types and avoid illegal values.</p>
</br>
<p>The app must be persistent. That is, exiting and fully stopping the app should not lose data. </p>
<p>Therefore,you need to store the data offline or online.</p>
</br>
<p>You can use a splash screen to decorate your app.</p>






