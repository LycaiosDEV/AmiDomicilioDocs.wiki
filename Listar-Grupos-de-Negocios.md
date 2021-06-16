# **Listamos Grupos/subGrupos de negocios**  

     WebData data = new WebData();
     data.Data.Add(groudID); //Id del grupo
     data.Data.Add(Name); //Nombre para mostrar

     if (isSub)
     {
        Globals.Socket.SendMessage(WebType.GetStoresSubGroup, data); //Enviamos peticion de subgrupo
     }
     else
     {
        Globals.Socket.SendMessage(WebType.GetStoresGroup, data); //Enviamos peticion de grupo
     }