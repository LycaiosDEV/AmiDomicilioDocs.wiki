# **Obtenenemos la informacion de articulo**

    WebMenu data = new WebMenu();
    data.negocioID = negocioID; //Id de negocio
    data.CategoriaID = CategoryID; //Id de la categoria en el negocio
    data.index = index; //Paginacion
    Globals.Socket.SendMessage(WebType.GetArticulo, data); //Enviamos la peticion al servidor