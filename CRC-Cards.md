<table>
    <tr>
        <th colspan="2">Mood</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>Store all mood event information, such as date and time, emotional state, etc.</td>
        <td>User</td>
    </tr>
    <tr>
        <td>Store the owner of the mood event</td>
        <td>DatabaseService</td>
    </tr>
    <tr>
        <td>Create mood posts based on user input</td>
        <td></td>
    </tr>
    <tr>
        <td>Add new user posts to database</td>
        <td></td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">MoodFilterState</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>Store filter options that the user picked</td>
        <td>DatabaseService</td>
    </tr>
    <tr>
        <td>Interact with the database queries to obtain filtered mood events</td>
        <td></td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">User</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>Store username</td>
        <td>DatabaseService</td>
    </tr>
    <tr>
        <td>Store basic profile info</td>
        <td></td>
    </tr>
</table>


<table>
    <tr>
        <th colspan="2">DatabaseService</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>Execute queries in the firebase with proper exception handling</td>
        <td>Mood</td>
    </tr>
    <tr>
        <td>Write and read information from the database as requested by the rest of the application</td>
        <td>User</td>
    </tr>
    <tr>
        <td></td>
        <td>MoodFilterState</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">OfflineDatabaseService</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>Store information locally until phone gets connectivity</td>
        <td>DatabaseService</td>
    </tr>
    <tr>
        <td>Sync with the database when connection is available</td>
        <td>Mood</td>
    </tr>
    <tr>
        <td></td>
        <td>User</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">MoodMap</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>Display mood event locations on a map</td>
        <td>Mood</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">MoodHistoryController</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>Load user's mood history list</td>
        <td>Mood</td>
    </tr>
    <tr>
        <td>Handle addition, editing, and deleting of moods with the database</td>
        <td>User</td>
    </tr>
    <tr>
        <td>Handle filtering of user's mood history list</td>
        <td>MoodFilterState</td>
    </tr>
    <tr>
        <td>Handle map generation of filtered mood events</td>
        <td>MoodMap</td>
    </tr>
    <tr>
        <td></td>
        <td>DatabaseService</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">MoodFollowingController</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>Load user's mood following list</td>
        <td>Mood</td>
    </tr>
    <tr>
        <td>Handle filtering of user's mood following list</td>
        <td>User</td>
    </tr>
    <tr>
        <td>Handle map generation of filtered mood events</td>
        <td>MoodFilterState</td>
    </tr>
    <tr>
        <td></td>
        <td>MoodMap</td>
    </tr>
    <tr>
        <td></td>
        <td>DatabaseService</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">UserController</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>Manager user's followers and following</td>
        <td>User</td>
    </tr>
    <tr>
        <td>Manage incoming and outgoing follow requests</td>
        <td>DatabaseService</td>
    </tr>
    <tr>
        <td>Handle people search</td>
        <td></td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">MoodPhotoHandler</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>Store and manage photos attached to mood events</td>
        <td>Mood</td>
    </tr>
    <tr>
        <td>Ensure image size does not exceed 65536 bytes </td>
        <td>DatabaseService </td>
    </tr>
</table>