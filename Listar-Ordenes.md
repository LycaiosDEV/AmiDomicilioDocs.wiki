Listamos todas las ordenes del cliente.


    WebData data = new WebData(); //Creamos la data
    data.Data.Add(Globals.User.Token); //Token de cliente
    data.Data.Add(page); //Numero de paginacion
    Globals.Socket.SendMessage(WebType.GetAllOrders, data); //Enviamos la peticion al servidor
