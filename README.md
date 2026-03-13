# deber1datos
primer deber de estructura de datos tema: catalogo de videojuegos
#include <iostream> //permite entrada de datos//
#include <iomanip> //permite formatear salida//
using namespace std;

class Videojuego{//clase principal, es el molde para nuentros objetos//
public:

    int id;
    string nombre;
    string genero;
    float precio;//definicion de variables//

    void mostrar(){//imprime el texto//
        cout<<left<<setw(5)<<id
            <<setw(30)<<nombre
            <<setw(20)<<genero
            <<setw(10)<<precio
            <<endl;//paret vacia que nos permite imprimir con un formato no debuelve nada al ser void//
    }
};

bool textoValido(string texto){
    return !texto.empty();
}//metodo para evitar espacios vacios//

int main(){//parte principal del programa//

    cout<<"========================================\n";
    cout<<"      SISTEMA CATALOGO DE VIDEOJUEGOS\n";
    cout<<"========================================\n";

    Videojuego catalogo[100] = {//definicion del vector que almacenara los datos hasta 100//

        {1,"The Legend of Zelda","Aventura",60},
        {2,"FIFA 24","Deporte",50},
        {3,"Call of Duty","Accion",70},
        {4,"Mario Kart","Carreras",55},
        {5,"Minecraft","Sandbox",40},
        {6,"Fortnite","Battle Royale",0},
        {7,"Resident Evil","Terror",65},
        {8,"Grand Theft Auto","Accion",70},
        {9,"Halo Infinite","Shooter",60},
        {10,"Pokemon Scarlet","RPG",50}

    };//datos ya definidos//

    int contador = 10;// contador de cuantos titulos se han ingresado//
    int opcion;//guarda la opcion elegida por el usuario//

    do{//metodo que realizara constantemente algo hasta salir del bucle//

        cout<<"\n------------- MENU -------------\n";
        cout<<"1. Registrar videojuego\n";
        cout<<"2. Mostrar catalogo\n";
        cout<<"3. Buscar videojuego\n";
        cout<<"4. Modificar videojuego\n";
        cout<<"5. Eliminar videojuego\n";
        cout<<"6. Reporte final\n";
        cout<<"7. Salir\n";
        cout<<"Seleccione una opcion: ";//imprecion del menu//

        cin>>opcion;
        cin.ignore();//limpia el buffer/

        if(opcion==1){//agregar videojuego//

            cout<<"\n--- REGISTRO DE VIDEOJUEGO ---\n";

            cout<<"ID: ";
            cin>>catalogo[contador].id;//como se pedira cafa campo al ingresar datos//
            cin.ignore();

            do{//pide texto y lo valida//
                cout<<"Nombre: ";
                getline(cin,catalogo[contador].nombre);//con get line se posiciona el el vector y altera su contenido como se le especifica hacerlo//
            }while(!textoValido(catalogo[contador].nombre));

            do{//pide texto y lo valida//
                cout<<"Genero: ";
                getline(cin,catalogo[contador].genero);//el getline altera el campo definido para intrpducir los datos//
            }while(!textoValido(catalogo[contador].genero));

            cout<<"Precio: ";
            cin>>catalogo[contador].precio;

            contador++;//añade el nuevo titulo//
        }

        if(opcion==2){//impresion del catalogo//

            cout<<"\n========== CATALOGO ==========\n";

            cout<<left<<setw(5)<<"ID"
                <<setw(30)<<"NOMBRE"
                <<setw(20)<<"GENERO"
                <<setw(10)<<"PRECIO"<<endl;

            cout<<"-------------------------------------------------------------\n";

            for(int i=0;i<contador;i++){
                catalogo[i].mostrar();//recorre el vector empesando por 0 y usando el contador para seguir hasta el final//
            }

        }

        if(opcion==3){//buscador//

            int buscar;
            bool encontrado=false;//definicion de variables//

            cout<<"Ingrese ID a buscar: ";
            cin>>buscar;

            for(int i=0;i<contador;i++){//pasa por cada celda del vector//

                if(catalogo[i].id==buscar){

                    cout<<"\nVideojuego encontrado:\n";

                    cout<<"ID: "<<catalogo[i].id<<endl;
                    cout<<"Nombre: "<<catalogo[i].nombre<<endl;
                    cout<<"Genero: "<<catalogo[i].genero<<endl;
                    cout<<"Precio: "<<catalogo[i].precio<<endl;

                    encontrado=true;//este metodo junto con el for busca coincidencias en cada celda y da un resultado//
                }
            }

            if(!encontrado){
                cout<<"Videojuego no encontrado\n";//no se encontro ningun resultado//
            }

        }

        if(opcion==4){//modifica los titulos ya existentes//

    int buscar;
    bool encontrado=false;//volvemos a definir variables//

    cout<<"Ingrese ID a modificar: ";
    cin>>buscar;
    cin.ignore();

    for(int i=0;i<contador;i++){//pasa por cada celda del vecto similar al buscador anterior//

        if(catalogo[i].id==buscar){

            cout<<"\n--- NUEVOS DATOS ---\n";

            do{
                cout<<"Nuevo nombre: ";
                getline(cin,catalogo[i].nombre);
            }while(!textoValido(catalogo[i].nombre));//cambia el nombre en el vector con getline eliminando el anterio//

            do{
                cout<<"Nuevo genero: ";
                getline(cin,catalogo[i].genero);
            }while(!textoValido(catalogo[i].genero));//cambia el genero con getline y altera su contenido//

            cout<<"Nuevo precio: ";
            cin>>catalogo[i].precio;
            cin.ignore();

            encontrado=true;//si se encuentra con el do se para por cada campo para alterar su contenido al finalizar modifica el contenido// 
        }

    }

    if(!encontrado){
        cout<<"Videojuego no encontrado\n";
    }//no se encontro ninguna coincidencia//
}

        

        if(opcion==5){//eliminar titulo//

            int buscar;
            bool encontrado=false;//varialbes definidas//

            cout<<"Ingrese ID a eliminar: ";
            cin>>buscar;//busca con el id//

            for(int i=0;i<contador;i++){//se vuele a usar el mismo metodo para buscar en cada celda del vector//

                if(catalogo[i].id==buscar){

                    for(int j=i;j<contador-1;j++){
                        catalogo[j]=catalogo[j+1];
                    }

                    contador--;
                    encontrado=true;

                    cout<<"Videojuego eliminado\n";//al encontrar coincidencias elimina el contenido de las celdas y modifica el contador//
                }
            }

            if(!encontrado){
                cout<<"Videojuego no encontrado\n";
            }//no se encontraron coincidencias//

        }

        if(opcion==6){//reporte final//

            cout<<"\n========== REPORTE FINAL ==========\n";

            cout<<left<<setw(5)<<"ID"
                <<setw(30)<<"NOMBRE"
                <<setw(20)<<"GENERO"
                <<setw(10)<<"PRECIO"<<endl;

            cout<<"-------------------------------------------------------------\n";

            for(int i=0;i<contador;i++){
                catalogo[i].mostrar();
            }

            cout<<"\nTotal de videojuegos registrados: "<<contador<<endl;

        }//imprime una lista actualizada de todos los campos del vector pra ver su modificaion//

    }while(opcion!=7);

    cout<<"\nSistema finalizado.\n";//termina con todo la ejecucion del programa//

}
