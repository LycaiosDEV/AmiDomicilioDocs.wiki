Listamos todas las ordenes del cliente.


    WebData data = new WebData();
    data.Data.Add(Globals.User.Token); //Token de cliente
    data.Data.Add(page); //Numero de paginacion
    Globals.Socket.SendMessage(WebType.GetAllOrders, data);
