# API REST docs

### PUT
|Path|Descripción|
|:--|---|
|[Company](./PUT_Company)| Crea una compañia |
|Company/[Group](./PUT_Company_Group)| Crea un grupo dentro de una compañia |
|Company/[User](./PUT_Company_User)| Añade un usuario dentro de una compañia |
|Company/Group/[User](./PUT_Company_Group_User)| Añade un usuario dentro de un grupo de una compañia |
|Company/Group/[Date](./PUT_Company_Group_Date)| Añade una fecha dentro de un grupo de una compañia |
|Company/Group/Date/[User](./PUT_Company_Group_Date_User)| Añade un usuario dentro de una fecha dentro de un grupo de una compañia |

### DELETE
|Path|Descripción|
|:--|---|
|[Company](./DELETE_Company)| Elimina una compañia |
|Company/[User](./DELETE_Company_User)| Elimina a un usuario dentro de una compañia |
|Company/[Group](./DELETE_Company_Group)| Elimina un grupo dentro de una compañia |
|Company/Group/[User](./DELETE_Company_Group_User)| Elimina un usuario dentro de un grupo de una compañia |
|Company/Group/[Date](./DELETE_Company_Group_Date)| Elimina una fecha dentro de un grupo de una compañia |

### POST
|Path|Descripción|
|:--|---|
|User/[Search](./POST_User_Search)| Devuelve un array de nombres de usuario en función de una busqueda |
|Company/Invitation/[Response](./POST_Company_Invitation_Response)| Responde a una invitación para unirse a una compañia |
|Company/Invitation/[Invite](./POST_Company_Invitation_Invite)| Permite enviar una invitación para unirse a una compañia |
|Account/[Login](./POST_Account_Login)| Permite realizar un login |
|Account/[Register](./POST_Account_Register)| Permite registrar una cuente|
|Account/[Validator](./POST_Account_Validator)| Permite verificar si las credenciales del usuario son validas |
|Account/[Payment](./POST_Account_Payment)| Permite realizar un pago |

### GET
|Path|Descripción|
|:--|---|
|[User](./GET_User)| Devuelve información de un usuario |
|User/[Invitations](./GET_User_Invitations)| Devuelve las invitaciones actuales del usuario |
|User/[Companies](./GET_User_Companies)| Devuelve información de las compañias a las que pertenece el usuario |
|User/[Groups](./GET_User_Groups)| Devuelve informació de los grupos a los que pertenece el usuario |
|User/[Dates](./GET_User_Dates)| Devuelve información de todas las fechas que pertenence el usuario |
|User/[UUID](./GET_User_UUID)| Devuelve la uuid del username introducido |
|User/Company/[Groups](./GET_User_Company_Groups)| Devuelve información de los grupos de una compañia concreta de los que pertenece el usuario |
|[Company](./GET_Company)| Devuelve información de una compañia concreta |
|Company/[Users](./GET_Company_Users)| Devuelve los usuarios de una compañia concreta |
|Company/[Groups](./GET_Company_Groups)| Devuelve los grupos de una compañia concreta |
|Company/[Group](./GET_Company_Group)| Devuelve un grupo de una compañia concreta |
|Company/Group/[Users](./GET_Company_Group_Users)| Devuelve los usuarios de un grupo de una compañia concreta |
|Company/Group/[Dates](./GET_Company_Group_Dates)| Devuelve las fechas de un grupo de una compañia concreta |
|Company/Group/[Date](./GET_Company_Group_Date)| Devuelve la fecha de un grupo de una compañia concreta |
|Company/Group/Date/[Users](./GET_Company_Group_Date_Users)| Devuelve los usuarios de una fecha de un grupo de una compañia concreta |
|Info/[Version](./GET_Info_Version)| Devuelve la versión actual de la API |
|[Countries](./GET_Countries)| Devuelve los paises y sus códigos disponibles |