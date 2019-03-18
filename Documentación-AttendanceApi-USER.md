<table class="blog-comparison"> 
  <tbody>
    <tr> 
      <th valign="top"> Titulo </th> 
      <td> 
        <h3>Index Users</h3> 
        <p></p> 
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> URL </th> 
      <td> 
        <b>
          <code>/users</code> <!-- or <code>/users/:id</code> or <code>/users?id=:id</code>  -->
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
        <code>firstname=[firstname]</code> 
        <br>
        <code>lastname=[lastname]</code> 
        <br>
        <code>rl=[role]</code> 
        <br>
        <code>dni=[dni]</code> 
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
        <span class="caption">Headers</span>
        <br>
        <pre>
          /users?rl=employee&firstname=rodrigo
        </pre> 
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> Success Response </th> 
      <td> 
        <b>Code:</b> 200 <br> 
        <b>Content:</b> 
        <code> 
          {
            [
              "address": [address],
              "dni": [dni],
              "email": [email],
              "firstname": [firstname],
              "id": [id],
              "lastname": [lastname],
              "phone": [phone],
              "role": [role]
            ],
            [
              "address": [address],
              "dni": [dni],
              "email": [email],
              "firstname": [firstname],
              "id": [id],
              "lastname": [lastname],
              "phone": [phone],
              "role": [role]
            ]
          }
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
        <h3> Create User </h3> 
        <p></p> 
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> URL </th> 
      <td> 
        <b>
          <code>/signup</code> <!-- or <code>/users/:id</code> or <code>/users?id=:id</code>  -->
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
        <code>email=[string]</code>
        <br>
        <code>password=[string]</code>
        <br>
        <code>firstname=[string]</code> 
        <br>
        <code>lastname=[string]</code> 
        <br><br>
        <span class="caption">Headers</span>
        <br><br>
        <code>Authorization=[auth_token]</code> 
        <br><br>      
        <b>Optional:</b> <br> 
        <code>dni=[string]</code> 
        <br>
        <code>address=[string]</code> 
        <br>
        <code>phone=[string]</code> 
        <br>
        <code>role=["admin" or "employee"]</code> 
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
            email : [string],
            password : [alphanumeric].
            firstname : [string],
            lastname : [string],
            dni : [string]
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
          { message: "Account created successfully" }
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
        <span class="caption">Al crear un usuario sin rol, por defecto es "employee".</span> <br>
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
        <h3>Show User</h3> 
        <p></p> 
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> URL </th> 
      <td> 
        <b>
          <code>/users/:id</code> <!-- or <code>/users/:id</code> or <code>/users?id=:id</code>  -->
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
            "address": [address],
            "dni": [dni],
            "email": [email],
            "firstname": [firstname],
            "id": [id],
            "lastname": [lastname],
            "phone": [phone],
            "role": [role]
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
        <b>Content:</b> <code> { message: "Couldn't find User with 'id'=[id]" }</code>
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
        <h3>Update User</h3> 
        <p></p> 
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> URL </th> 
      <td> 
        <b>
          <code>/users/:id</code> <!-- or <code>/users/:id</code> or <code>/users?id=:id</code>  -->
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
            email : [string],
            firstname : [string],
            lastname : [string],
            dni : [string]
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
        <h3>Destroy User</h3> 
        <p></p> 
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> URL </th> 
      <td> 
        <b>
          <code>/users/:id</code> <!-- or <code>/users/:id</code> or <code>/users?id=:id</code>  -->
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
        <b>Content:</b> <code> { message: "Couldn't find User with 'id'=[id]" }</code>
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