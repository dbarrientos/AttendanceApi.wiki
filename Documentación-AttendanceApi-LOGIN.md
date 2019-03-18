<table class="blog-comparison"> 
  <tbody>
    <tr> 
      <th valign="top"> Titulo </th> 
      <td> 
        <h3> Admin Log in</h3> 
        <p></p> 
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> URL </th> 
      <td> 
        <b>
          <code>/auth/admin_login</code> <!-- or <code>/users/:id</code> or <code>/users?id=:id</code>  -->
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
        <code>email=[string]</code>
        <br>
        <code>password=[string]</code> 
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> Parametros </th> 
      <td> 
        <b>Example:</b> <br> 
        <pre>
          {
            email : [string],
            password : [alphanumeric]
          }
        </pre>
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> Success Response </th> 
      <td> 
        <b>Code:</b> 200 <br> 
        <b>Content:</b> 
        <code> 
          { auth_token: [token_autenticación], uid: [id_usuario] }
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
        <span class="caption">El token enviado se renueva en cada inicio de sesión.</span> <br> 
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
        <h3>User Log in</h3> 
        <p></p> 
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> URL </th> 
      <td> 
        <b>
          <code>/auth/user_login</code> <!-- or <code>/users/:id</code> or <code>/users?id=:id</code>  -->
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
        <code>email=[string]</code>
        <br>
        <code>password=[string]</code> 
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> Parametros </th> 
      <td> 
        <b>Example:</b> <br> 
        <pre>
          {
            email : [string],
            password : [alphanumeric]
          }
        </pre>
      </td> 
    </tr> 
    <tr> 
      <th valign="top"> Success Response </th> 
      <td> 
        <b>Code:</b> 200 <br> 
        <b>Content:</b> 
        <code> 
          { auth_token: [token_autenticación], uid: [id_usuario] }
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
        <span class="caption">El token enviado se renueva en cada inicio de sesión.</span> <br> 
      </td> 
    </tr>
  </tbody>
</table>
<hr>
