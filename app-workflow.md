<li>User opens the Cardiac Recorder app.
<li>The Home screen displays a list of recorded blood pressure data entries.</li>
<li>The data entries are fetched from a local SQLite database managed by the dbmanager class.</li>
<li>User can scroll through the list to view recorded data entries.</li>
<li>Tapping on a data entry opens the detailed view in the detailsActivity screen.</li>
<li>The detailsActivity screen shows heart rate, systolic pressure, diastolic pressure, comment, date, and time.</li>
<li>The data for the detailed view is retrieved from the local SQLite database.</li>
<li>User can edit the data entry by tapping the Edit button.</li>
<li>The EditActivity screen opens, allowing the user to modify heart rate, systolic pressure, diastolic pressure, and comment.</li>
<li>Upon saving the changes, the updated data is stored back in the local SQLite database.</li>
<li>User can delete a data entry by long-pressing on it in the Home screen.</li>
<li>A confirmation dialog appears, and if confirmed, the corresponding data is deleted from the SQLite database.</li>
<li>The app provides an "Add Data" feature on the Home screen.</li>
<li>Tapping the Add button opens the addDataActivity screen.</li>
<li> enters heart rate, systolic pressure, diastolic pressure, and comment for the new data entry.</li>
<li>Upon tapping the Add button, the data is inserted into the local SQLite database.</li>
<li>The app returns to the Home screen, and the new data entry is displayed in the list.</li>
<li>The Cardi Doctor app effectively utilizes a local SQLite database to store, retrieve, update, and delete blood pressure data, ensuring efficient and reliable data management within the app.</li>