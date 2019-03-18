<table class="blog-comparison"> 
  <tbody>
    <tr> 
      <th valign="top"> Titulo </th> 
      <td> 
        <h3>Index Attendances</h3> 
        <p></p> 
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> URL </th> 
      <td> 
        <b>
          <code>/attendances</code> <!-- or <code>/users/:id</code> or <code>/users?id=:id</code>  -->
        </b> 
        <p></p> 
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> Method </th> 
      <td> 
        <span class="caption">Request de tipo</span> 
        <br> 
        <b>
          <code>GET</code>
          <!-- <code>GET</code> | <code>POST</code> | <code>DELETE</code> | <code>PUT</code>  -->
        </b> 
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> URL Params </th> 
      <td>
        <b>Required:</b> <br> 
        <br>
        <span class="caption">Headers</span>
        <br><br>
        <code>Authorization=[auth_token]</code> 
        <br><br>
        <b>Optional:</b> <br> 
        <br>
        <span class="caption">URL</span>
        <br><br>
        <code>usr=[user_id(integer)]</code> 
        <br>
        <code>a_date_from=[FechaDesde(date)]</code> 
        <br>
        <code>a_date_to=[FechaHasta(date)]</code> 
        <br>
        <code>a_date=[Fecha(date)]</code> 
        <br>
      </td>
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> Parametros </th> 
      <td> 
        <b>Example:</b> <br> 
        <span class="caption">Headers</span>
        <br>
        <pre>
          {
            content-type: "application/json", 
            accept: "application/json",
            Authorization: [auth_token]
          }
        </pre> 
        <br><br>
        <span class="caption">URL</span>
        <br>
        <pre>
          /attendances?usr=12
        </pre> 
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> Success Response </th> 
      <td> 
        <b>Code:</b> 200 <br> 
        <b>Content:</b> 
        <code> 
          [
            {
              "attendance_date": "2019-03-16",
              "checkin": "2000-01-01T06:05:10.000Z",
              "checkout": null,
              "created_at": "2019-03-17T02:40:22.214Z",
              "id": 2,
              "updated_at": "2019-03-17T02:40:22.214Z",
              "user": {
                  "email": "flo@yahoo.com",
                  "firstname": "Anderson",
                  "lastname": "Oberbrunner"
              },
              "user_id": 5
            },
            {
              "attendance_date": "2019-03-16",
              "checkin": "2000-01-01T07:00:11.000Z",
              "checkout": null,
              "created_at": "2019-03-17T02:41:22.081Z",
              "id": 3,
              "updated_at": "2019-03-17T02:41:22.081Z",
              "user": {
                  "email": "thomas@hotmail.com",
                  "firstname": "Warner",
                  "lastname": "Franecki"
              },
              "user_id": 6
            }
          ]
        </code><br> 
      </td>
    </tr> 
    <tr> 
      <th valign="top"> Error Response </th> 
      <td> 
        <b>Code:</b> 401 UNAUTHORIZED <br> 
        <b>Content:</b> <code> { message : "Unauthorized request" }</code>
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> Notes </th> 
      <td> 
        <span class="caption">El token debe ser enviado dentro de los headers.</span> <br> 
      </td> 
    </tr>
  </tbody>
</table>
<hr>


<table class="blog-comparison"> 
  <tbody>
    <tr> 
      <th valign="top"> Titulo </th> 
      <td> 
        <h3> Create Attendance </h3> 
        <p></p> 
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> URL </th> 
      <td> 
        <b>
          <code>/attendances</code> <!-- or <code>/users/:id</code> or <code>/users?id=:id</code>  -->
        </b> 
        <p></p> 
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> Method </th> 
      <td> 
        <span class="caption">Request de tipo</span> 
        <br> 
        <b>
          <code>POST</code>
          <!-- <code>GET</code> | <code>POST</code> | <code>DELETE</code> | <code>PUT</code>  -->
        </b> 
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> URL Params </th> 
      <td> 
        <b>Required:</b> <br> 
        <br>
        <span class="caption">Body</span>
        <br><br>
        <code>checkin=[time]</code>
        <br>
        <code>attendance_date=[date]</code>
        <br>
        <code>user_id=[integer]</code> 
        <br>
        <span class="caption">Headers</span>
        <br><br>
        <code>Authorization=[auth_token]</code> 
        <br><br>      
        <b>Optional:</b> <br> 
        <code>checkout=[time]</code> 
        <br>
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> Parametros </th> 
      <td> 
        <b>Example:</b> <br> 
        <span class="caption">Body</span>
        <br>
        <pre>
          {
            user_id : [integer],
            attendance_date: [date]
            checkin : [time]
          }
        </pre>
        <span class="caption">Headers</span>
        <br>
        <pre>
          {
            content-type: "application/json", 
            accept: "application/json",
            Authorization: [auth_token]
          }
        </pre> 
        <br>
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> Success Response </th> 
      <td> 
        <b>Code:</b> 200 <br> 
        <b>Content:</b> 
        <code> 
          { message: "Attendance created successfully" }
        </code><br> 
      </td>
    </tr> 
    <tr> 
      <th valign="top"> Error Response </th> 
      <td> 
        <b>Code:</b> 401 UNAUTHORIZED <br> 
        <b>Content:</b> <code> { message : "Unauthorized request" }</code>
        <br>
        <b>Code:</b> 422 UNPROCESSABLE ENTITY <br> 
        <b>Content:</b> <code> { message : "Validation failed..." }</code>
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> Notes </th> 
      <td> 
      </td> 
    </tr>
  </tbody>
</table>
<hr>


<table class="blog-comparison"> 
  <tbody>
    <tr> 
      <th valign="top"> Titulo </th> 
      <td> 
        <h3>Show Attendance</h3> 
        <p></p> 
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> URL </th> 
      <td> 
        <b>
          <code>/attendances/:id</code> <!-- or <code>/users/:id</code> or <code>/users?id=:id</code>  -->
        </b> 
        <p></p> 
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> Method </th> 
      <td> 
        <span class="caption">Request de tipo</span> 
        <br> 
        <b>
          <code>GET</code>
          <!-- <code>GET</code> | <code>POST</code> | <code>DELETE</code> | <code>PUT</code>  -->
        </b> 
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> URL Params </th> 
      <td>
        <b>Required:</b> <br> 
        <br>
        <span class="caption">Headers</span>
        <br><br>
        <code>Authorization=[auth_token]</code> 
        <br>
      </td>
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> Parametros </th> 
      <td> 
        <b>Example:</b> <br> 
        <span class="caption">Headers</span>
        <br>
        <pre>
          {
            content-type: "application/json", 
            accept: "application/json",
            Authorization: [auth_token]
          }
        </pre> 
        <br>
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> Success Response </th> 
      <td> 
        <b>Code:</b> 200 <br> 
        <b>Content:</b> 
        <code> 
        {
          "attendance_date": "2019-03-16",
          "checkin": "2000-01-01T06:05:10.000Z",
          "checkout": null,
          "created_at": "2019-03-17T02:40:22.214Z",
          "id": 2,
          "updated_at": "2019-03-17T02:40:22.214Z",
          "user": {
              "email": "flo@yahoo.com",
              "firstname": "Anderson",
              "lastname": "Oberbrunner"
          },
          "user_id": 5
        }
        </code><br> 
      </td>
    </tr> 
    <tr> 
      <th valign="top"> Error Response </th> 
      <td> 
        <b>Code:</b> 401 UNAUTHORIZED <br> 
        <b>Content:</b> <code> { message : "Unauthorized request" }</code>
        <br>
        <b>Code:</b> 404 NOT FOUND <br> 
        <b>Content:</b> <code> { message: "Couldn't find Attendance with 'id'=[id]" }</code>
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> Notes </th> 
      <td> 
        <span class="caption">El token debe ser enviado dentro de los headers.</span> <br> 
      </td> 
    </tr>
  </tbody>
</table>
<hr>


<table class="blog-comparison"> 
  <tbody>
    <tr> 
      <th valign="top"> Titulo </th> 
      <td> 
        <h3>Update Attendance</h3> 
        <p></p> 
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> URL </th> 
      <td> 
        <b>
          <code>/attendances/:id</code> <!-- or <code>/users/:id</code> or <code>/users?id=:id</code>  -->
        </b> 
        <p></p> 
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> Method </th> 
      <td> 
        <span class="caption">Request de tipo</span> 
        <br> 
        <b>
          <code>PUT</code>
          <!-- <code>GET</code> | <code>POST</code> | <code>DELETE</code> | <code>PUT</code>  -->
        </b> 
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> URL Params </th> 
      <td> 
        <b>None</b> <br>
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> Parametros </th> 
      <td> 
        <b>Example:</b> <br> 
        <span class="caption">Body</span>
        <br>
        <pre>
          {
            "attendance_date": "2019-03-16",
            "checkin": "2000-01-01T06:05:10.000Z",
            "checkout": null,
            "created_at": "2019-03-17T02:40:22.214Z",
            "id": 2,
            "updated_at": "2019-03-17T02:40:22.214Z",
            "user_id": 5
          }
        </pre>
        <span class="caption">Headers</span>
        <br>
        <pre>
          {
            content-type: "application/json", 
            accept: "application/json",
            Authorization: [auth_token]
          }
        </pre> 
        <br>
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> Success Response </th> 
      <td> 
        <b>Code:</b> 204 NO CONTENT<br> 
        <b>Content:</b> 
        <code> 
          {}
        </code><br> 
      </td>
    </tr> 
    <tr> 
      <th valign="top"> Error Response </th> 
      <td> 
        <b>Code:</b> 401 UNAUTHORIZED <br> 
        <b>Content:</b> <code> { message : "Unauthorized request" }</code>
        <br>
        <b>Code:</b> 404 NOT FOUND <br> 
        <b>Content:</b> <code> { message: "Couldn't find User with 'id'=[id]" }</code>
        <br>
        <b>Code:</b> 422 UNPROCESSABLE ENTITY <br> 
        <b>Content:</b> <code> { message : "Validation failed..." }</code>
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> Notes </th> 
      <td> 
        <span class="caption">El token debe ser enviado dentro de los headers.</span> <br> 
      </td> 
    </tr>
  </tbody>
</table>
<hr>



<table class="blog-comparison"> 
  <tbody>
    <tr> 
      <th valign="top"> Titulo </th> 
      <td> 
        <h3>Destroy Attendance</h3> 
        <p></p> 
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> URL </th> 
      <td> 
        <b>
          <code>/attendance/:id</code> <!-- or <code>/users/:id</code> or <code>/users?id=:id</code>  -->
        </b> 
        <p></p> 
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> Method </th> 
      <td> 
        <span class="caption">Request de tipo</span> 
        <br> 
        <b>
          <code>DELETE</code>
          <!-- <code>GET</code> | <code>POST</code> | <code>DELETE</code> | <code>PUT</code>  -->
        </b> 
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> URL Params </th> 
      <td> 
        <b>None</b> <br>
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> Parametros </th> 
      <td> 
        <b>Example:</b> <br> 
        <span class="caption">Headers</span>
        <br>
        <pre>
          {
            content-type: "application/json", 
            accept: "application/json",
            Authorization: [auth_token]
          }
        </pre> 
        <br>
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> Success Response </th> 
      <td> 
        <b>Code:</b> 204 NO CONTENT<br> 
        <b>Content:</b> 
        <code> 
          {}
        </code><br> 
      </td>
    </tr> 
    <tr> 
      <th valign="top"> Error Response </th> 
      <td> 
        <b>Code:</b> 401 UNAUTHORIZED <br> 
        <b>Content:</b> <code> { message : "Unauthorized request" }</code>
        <br>
        <b>Code:</b> 404 NOT FOUND <br> 
        <b>Content:</b> <code> { message: "Couldn't find Attendance with 'id'=[id]" }</code>
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> Notes </th> 
      <td> 
        <span class="caption">El token debe ser enviado dentro de los headers.</span> <br> 
      </td> 
    </tr>
  </tbody>
</table>
<hr>