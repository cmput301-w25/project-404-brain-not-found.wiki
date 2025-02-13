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
        <td></td>
    </tr>
    <tr>
        <td>Store basic profile info</td>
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
        <th colspan="2">DatabaseService</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>Execute queries in the firebase with proper exception handling</td>
        <td>MoodFilterState</td>
    </tr>
    <tr>
        <td>Write and read information from the database as requested by the rest of the application</td>
        <td>Mood</td>
    </tr>
    <tr>
        <td></td>
        <td>User</td>
    </tr>
</table>