#include <iostream>
#include <fstream>
#include <sstream>
#include <vector>
#include <string>
#include <iomanip>
#include <limits>
#include <cstdlib>

using namespace std;

// ==================== ESTRUCTURAS DE DATOS ====================

struct Empleado {
    int id;
    string nombre;
    string rol; // "Gerente" o "Cajero"
    string password;
};

struct Producto {
    int id;
    string nombre;
    double precio;
    int stock;
};

struct ItemCarrito {
    int idProducto;
    string nombreProducto;
    double precioUnitario;
    int cantidad;

    double subtotal() const {
        return precioUnitario * cantidad;
    }
};

struct TarjetaBanco {
    string numero;
    string nip;
    double saldo;
};

struct RegistroVenta {
    string empleado;
    string producto;
    double total;
};

// ==================== DATOS INICIALES VISIBLES EN EL CODIGO ====================

// Empleados visibles: {ID, Nombre, Rol, Contrasena}
const vector<Empleado> EMPLEADOS_INICIALES = {
    {101, "TERESA RAMIRES", "Gerente", "admin123"},
    {102, "SEBASTIAN CABALLERO",  "Cajero",  "caja123"},
    {103, "SHIMA RODRIGUEZ", "Cajero",  "caja456"}
};

// Catalogo de 12 servicios/productos de peluqueria: {ID, Nombre, Precio, Stock}
const vector<Producto> PRODUCTOS_INICIALES = {
    {1,  "Corte Caballero",          180.00, 50},
    {2,  "Corte Dama y Peinado",     280.00, 40},
    {3,  "Tinte Completo",           650.00, 25},
    {4,  "Rayitos / Balayage",      1200.00, 15},
    {5,  "Cepillado y Planchado",    220.00, 45},
    {6,  "Tratamiento Keratina",     950.00, 20},
    {7,  "Manicure Spa",             240.00, 30},
    {8,  "Pedicure Gel",             320.00, 25},
    {9,  "Shampoo Hidratante 500ml", 195.00, 18},
    {10, "Mascarilla Reparadora",    260.00, 14},
    {11, "Aceite de Argan 100ml",    210.00, 22},
    {12, "Cera Modeladora Mate",     150.00, 30}
};

// Tarjetas bancarias iniciales: {NumeroTarjeta, NIP, Saldo}
const vector<TarjetaBanco> TARJETAS_INICIALES = {
    {"4152310011112222", "1234", 3500.00},
    {"5579000033334444", "4321", 1200.00},
    {"4915110055556666", "9876",  500.00}
};

// ==================== NOMBRES DE ARCHIVOS ====================

const string ARCHIVO_EMPLEADOS = "empleados.txt";
const string ARCHIVO_PRODUCTOS = "productos.txt";
const string ARCHIVO_BANCO     = "banco.txt";
const string ARCHIVO_HISTORIAL = "historial_ventas.txt";

// ==================== UTILIDADES DE CONSOLA ====================

void limpiarPantalla() {
#ifdef _WIN32
    system("cls");
#else
    system("clear");
#endif
}

void pausarConsola() {
    cout << "\nPresione ENTER para continuar...";
    cin.ignore(numeric_limits<streamsize>::max(), '\n');
    cin.get();
}

int leerEntero(const string& mensaje) {
    int valor;
    while (true) {
        cout << mensaje;
        if (cin >> valor) {
            return valor;
        }
        cout << "[Error] Ingrese un numero entero valido.\n";
        cin.clear();
        cin.ignore(numeric_limits<streamsize>::max(), '\n');
    }
}

double leerDouble(const string& mensaje) {
    double valor;
    while (true) {
        cout << mensaje;
        if (cin >> valor) {
            return valor;
        }
        cout << "[Error] Ingrese un monto numerico valido.\n";
        cin.clear();
        cin.ignore(numeric_limits<streamsize>::max(), '\n');
    }
}

string trim(const string& str) {
    size_t inicio = str.find_first_not_of(" \t\r\n");
    if (inicio == string::npos) return "";
    size_t fin = str.find_last_not_of(" \t\r\n");
    return str.substr(inicio, fin - inicio + 1);
}

// ==================== PERSISTENCIA DE ARCHIVOS ====================

void guardarEmpleados(const vector<Empleado>& lista) {
    ofstream archivo(ARCHIVO_EMPLEADOS);
    for (const auto& emp : lista) {
        archivo << emp.id << "|" << emp.nombre << "|" << emp.rol << "|" << emp.password << "\n";
    }
    archivo.close();
}

vector<Empleado> cargarEmpleados() {
    ifstream verificar(ARCHIVO_EMPLEADOS);
    if (!verificar.is_open()) {
        guardarEmpleados(EMPLEADOS_INICIALES);
    } else {
        verificar.close();
    }

    vector<Empleado> lista;
    ifstream archivo(ARCHIVO_EMPLEADOS);
    string linea;
    while (getline(archivo, linea)) {
        linea = trim(linea);
        if (linea.empty()) continue;
        stringstream ss(linea);
        string campo;
        Empleado emp;

        if (!getline(ss, campo, '|')) continue;
        emp.id = stoi(trim(campo));
        if (!getline(ss, campo, '|')) continue;
        emp.nombre = trim(campo);
        if (!getline(ss, campo, '|')) continue;
        emp.rol = trim(campo);
        if (!getline(ss, campo, '|')) continue;
        emp.password = trim(campo);

        lista.push_back(emp);
    }
    archivo.close();
    return lista;
}

void guardarProductos(const vector<Producto>& lista) {
    ofstream archivo(ARCHIVO_PRODUCTOS);
    for (const auto& prod : lista) {
        archivo << prod.id << "|" << prod.nombre << "|"
                << fixed << setprecision(2) << prod.precio << "|"
                << prod.stock << "\n";
    }
    archivo.close();
}

vector<Producto> cargarProductos() {
    ifstream verificar(ARCHIVO_PRODUCTOS);
    if (!verificar.is_open()) {
        guardarProductos(PRODUCTOS_INICIALES);
    } else {
        verificar.close();
    }

    vector<Producto> lista;
    ifstream archivo(ARCHIVO_PRODUCTOS);
    string linea;
    while (getline(archivo, linea)) {
        linea = trim(linea);
        if (linea.empty()) continue;
        stringstream ss(linea);
        string campo;
        Producto prod;

        if (!getline(ss, campo, '|')) continue;
        prod.id = stoi(trim(campo));
        if (!getline(ss, campo, '|')) continue;
        prod.nombre = trim(campo);
        if (!getline(ss, campo, '|')) continue;
        prod.precio = stod(trim(campo));
        if (!getline(ss, campo, '|')) continue;
        prod.stock = stoi(trim(campo));

        lista.push_back(prod);
    }
    archivo.close();
    return lista;
}

void guardarBanco(const vector<TarjetaBanco>& tarjetas) {
    ofstream archivo(ARCHIVO_BANCO);
    for (const auto& t : tarjetas) {
        archivo << t.numero << "|" << t.nip << "|"
                << fixed << setprecision(2) << t.saldo << "\n";
    }
    archivo.close();
}

vector<TarjetaBanco> cargarBanco() {
    ifstream verificar(ARCHIVO_BANCO);
    if (!verificar.is_open()) {
        guardarBanco(TARJETAS_INICIALES);
    } else {
        verificar.close();
    }

    vector<TarjetaBanco> tarjetas;
    ifstream archivo(ARCHIVO_BANCO);
    string linea;
    while (getline(archivo, linea)) {
        linea = trim(linea);
        if (linea.empty()) continue;
        stringstream ss(linea);
        string campo;
        TarjetaBanco t;

        if (!getline(ss, campo, '|')) continue;
        t.numero = trim(campo);
        if (!getline(ss, campo, '|')) continue;
        t.nip = trim(campo);
        if (!getline(ss, campo, '|')) continue;
        t.saldo = stod(trim(campo));

        tarjetas.push_back(t);
    }
    archivo.close();
    return tarjetas;
}

void guardarHistorialVenta(const string& empleado, const string& resumenProductos, double total) {
    ofstream archivo(ARCHIVO_HISTORIAL, ios::app);
    archivo << empleado << "|" << resumenProductos << "|"
            << fixed << setprecision(2) << total << "\n";
    archivo.close();
}

vector<RegistroVenta> cargarHistorialVentas() {
    vector<RegistroVenta> historial;
    ifstream archivo(ARCHIVO_HISTORIAL);
    if (!archivo.is_open()) return historial;

    string linea;
    while (getline(archivo, linea)) {
        linea = trim(linea);
        if (linea.empty()) continue;
        stringstream ss(linea);
        string campo;
        RegistroVenta reg;

        if (!getline(ss, campo, '|')) continue;
        reg.empleado = trim(campo);
        if (!getline(ss, campo, '|')) continue;
        reg.producto = trim(campo);
        if (!getline(ss, campo, '|')) continue;
        reg.total = stod(trim(campo));

        historial.push_back(reg);
    }
    archivo.close();
    return historial;
}

// ==================== TICKET DE VENTA ====================

void generarTicketArchivo(const Empleado& cajero, const vector<ItemCarrito>& carrito,
                          double subtotal, double propina, double granTotal,
                          const string& metodoPago, double montoRecibido, double cambio) {
    static int contadorTicket = 1;
    ostringstream nombreArchivo;
    nombreArchivo << "ticket_" << setw(3) << setfill('0') << contadorTicket++ << ".txt";

    ofstream ticket(nombreArchivo.str());
    ticket << "===========================================\n";
    ticket << "       PELUQUERIA ESTILO & ARMONIA         \n";
    ticket << "             TICKET DE VENTA               \n";
    ticket << "===========================================\n";
    ticket << "Atendio: " << cajero.nombre << " (" << cajero.rol << ")\n";
    ticket << "-------------------------------------------\n";
    ticket << left << setw(22) << "Servicio/Prod" << setw(5) << "Cant" << right << setw(12) << "Subtotal\n";
    for (const auto& item : carrito) {
        ticket << left << setw(22) << item.nombreProducto.substr(0, 21)
               << setw(5) << item.cantidad
               << right << setw(12) << fixed << setprecision(2) << item.subtotal() << "\n";
    }
    ticket << "-------------------------------------------\n";
    ticket << left << setw(27) << "Subtotal:" << right << setw(12) << fixed << setprecision(2) << subtotal << "\n";
    ticket << left << setw(27) << "Propina:" << right << setw(12) << fixed << setprecision(2) << propina << "\n";
    ticket << left << setw(27) << "GRAN TOTAL:" << right << setw(12) << fixed << setprecision(2) << granTotal << "\n";
    ticket << "Metodo de pago: " << metodoPago << "\n";
    if (metodoPago == "Efectivo") {
        ticket << left << setw(27) << "Recibido:" << right << setw(12) << fixed << setprecision(2) << montoRecibido << "\n";
        ticket << left << setw(27) << "Cambio:" << right << setw(12) << fixed << setprecision(2) << cambio << "\n";
    }
    ticket << "===========================================\n";
    ticket << "      Gracias por su preferencia!          \n";
    ticket.close();

    cout << "\n[Ticket generado exitosamente: " << nombreArchivo.str() << "]\n";
}

// ==================== MODULO DE COBRO ====================

double calcularSubtotalCarrito(const vector<ItemCarrito>& carrito) {
    double suma = 0.0;
    for (const auto& item : carrito) {
        suma += item.subtotal();
    }
    return suma;
}

void mostrarCarrito(const vector<ItemCarrito>& carrito) {
    cout << "\n--- CARRITO ACTUAL ---\n";
    if (carrito.empty()) {
        cout << "(El carrito esta vacio)\n";
        return;
    }
    cout << left << setw(6) << "ID"
         << setw(26) << "Servicio / Producto"
         << right << setw(10) << "Precio"
         << setw(8) << "Cant."
         << setw(12) << "Subtotal\n";
    cout << string(62, '-') << "\n";
    for (const auto& item : carrito) {
        cout << left << setw(6) << item.idProducto
             << setw(26) << item.nombreProducto.substr(0, 25)
             << right << setw(10) << fixed << setprecision(2) << item.precioUnitario
             << setw(8) << item.cantidad
             << setw(12) << fixed << setprecision(2) << item.subtotal() << "\n";
    }
    cout << string(62, '-') << "\n";
    cout << "Subtotal en tiempo real: $" << fixed << setprecision(2) << calcularSubtotalCarrito(carrito) << "\n";
}

void moduloCobro(const Empleado& usuarioActual, vector<Producto>& productos, vector<ItemCarrito>& carrito) {
    limpiarPantalla();
    double subtotal = calcularSubtotalCarrito(carrito);

    cout << "=== MODULO DE COBRO ===\n";
    mostrarCarrito(carrito);

    cout << "\nSeleccione propina sobre el subtotal ($" << fixed << setprecision(2) << subtotal << "):\n";
    cout << "1. Sin propina (0%)\n";
    cout << "2. 10%\n";
    cout << "3. 15%\n";
    cout << "4. 20%\n";
    cout << "5. Monto manual\n";

    int opPropina = leerEntero("Opcion: ");
    double propina = 0.0;

    switch (opPropina) {
        case 1: propina = 0.0; break;
        case 2: propina = subtotal * 0.10; break;
        case 3: propina = subtotal * 0.15; break;
        case 4: propina = subtotal * 0.20; break;
        case 5: {
            propina = leerDouble("Ingrese propina manual ($): ");
            if (propina < 0) propina = 0.0;
            break;
        }
        default:
            cout << "Opcion no valida, se asignara 0% de propina.\n";
            propina = 0.0;
            break;
    }

    double granTotal = subtotal + propina;
    cout << "\nSubtotal:   $" << fixed << setprecision(2) << subtotal << "\n";
    cout << "Propina:    $" << fixed << setprecision(2) << propina << "\n";
    cout << "GRAN TOTAL: $" << fixed << setprecision(2) << granTotal << "\n";

    cout << "\nSeleccione metodo de pago:\n";
    cout << "1. Efectivo\n";
    cout << "2. Tarjeta (Debito / Credito)\n";
    int metodo = leerEntero("Opcion: ");

    string metodoTexto = "";
    double montoRecibido = 0.0;
    double cambio = 0.0;
    bool pagoExitoso = false;

    if (metodo == 1) {
        while (true) {
            montoRecibido = leerDouble("Ingrese monto recibido en efectivo ($): ");
            if (montoRecibido >= granTotal) {
                cambio = montoRecibido - granTotal;
                metodoTexto = "Efectivo";
                pagoExitoso = true;
                cout << "Pago aprobado. Cambio a entregar: $" << fixed << setprecision(2) << cambio << "\n";
                break;
            } else {
                cout << "[Error] El monto recibido es menor al Gran Total ($" << fixed << setprecision(2) << granTotal << "). Intente de nuevo.\n";
            }
        }
    } else if (metodo == 2) {
        vector<TarjetaBanco> tarjetas = cargarBanco();
        string numTarjeta, nip;
        cout << "Ingrese numero de tarjeta: ";
        cin >> numTarjeta;
        cout << "Ingrese NIP: ";
        cin >> nip;

        bool encontrada = false;
        for (auto& t : tarjetas) {
            if (t.numero == trim(numTarjeta)) {
                encontrada = true;
                if (t.nip != trim(nip)) {
                    cout << "[Error] NIP incorrecto.\n";
                } else if (t.saldo < granTotal) {
                    cout << "[Error] Saldo insuficiente. Saldo disponible: $" << fixed << setprecision(2) << t.saldo << "\n";
                } else {
                    t.saldo -= granTotal;
                    guardarBanco(tarjetas);
                    metodoTexto = "Tarjeta";
                    pagoExitoso = true;
                    cout << "Pago con tarjeta aprobado. Nuevo saldo en cuenta: $" << fixed << setprecision(2) << t.saldo << "\n";
                }
                break;
            }
        }
        if (!encontrada) {
            cout << "[Error] Tarjeta no encontrada en el sistema bancario.\n";
        }
    } else {
        cout << "[Error] Metodo de pago no valido.\n";
    }

    if (!pagoExitoso) {
        cout << "\nEl cobro no pudo completarse. La orden permanece en el carrito.\n";
        pausarConsola();
        return;
    }

    string resumenItems = "";
    for (size_t i = 0; i < carrito.size(); ++i) {
        resumenItems += carrito[i].nombreProducto + " x" + to_string(carrito[i].cantidad);
        if (i + 1 < carrito.size()) resumenItems += ", ";

        for (auto& prod : productos) {
            if (prod.id == carrito[i].idProducto) {
                prod.stock -= carrito[i].cantidad;
                if (prod.stock < 0) prod.stock = 0;
                break;
            }
        }
    }

    guardarProductos(productos);
    guardarHistorialVenta(usuarioActual.nombre, resumenItems, granTotal);
    generarTicketArchivo(usuarioActual, carrito, subtotal, propina, granTotal, metodoTexto, montoRecibido, cambio);

    carrito.clear();
    pausarConsola();
}

// ==================== MODULO DE VENTAS ====================

void mostrarCatalogo(const vector<Producto>& productos) {
    cout << "\n--- CATALOGO DE PELUQUERIA ---\n";
    cout << left << setw(6) << "ID"
         << setw(28) << "Servicio / Producto"
         << right << setw(12) << "Precio"
         << setw(10) << "Stock\n";
    cout << string(56, '-') << "\n";
    for (const auto& p : productos) {
        cout << left << setw(6) << p.id
             << setw(28) << p.nombre.substr(0, 27)
             << right << setw(12) << fixed << setprecision(2) << p.precio
             << setw(10) << p.stock << "\n";
    }
    cout << string(56, '-') << "\n";
}

void moduloVentas(const Empleado& usuarioActual) {
    vector<Producto> productos = cargarProductos();
    vector<ItemCarrito> carrito;
    bool enVenta = true;

    while (enVenta) {
        limpiarPantalla();
        cout << "========================================================\n";
        cout << "   MODULO DE VENTAS - PELUQUERIA | Usuario: " << usuarioActual.nombre << "\n";
        cout << "========================================================\n";

        mostrarCatalogo(productos);
        mostrarCarrito(carrito);

        cout << "\nOpciones:\n";
        cout << "1. Agregar producto/servicio al carrito\n";
        cout << "2. Eliminar item del carrito\n";
        cout << "3. Proceder al Pago\n";
        cout << "4. Cancelar Orden\n";
        cout << "5. Salir al menu anterior\n";

        int opcion = leerEntero("Seleccione una opcion: ");

        if (opcion == 1) {
            int idProd = leerEntero("Ingrese el ID del producto/servicio: ");
            int cant = leerEntero("Ingrese la cantidad: ");

            if (cant <= 0) {
                cout << "[Error] La cantidad debe ser mayor que cero.\n";
                pausarConsola();
                continue;
            }

            const Producto* encontrado = nullptr;
            for (const auto& p : productos) {
                if (p.id == idProd) {
                    encontrado = &p;
                    break;
                }
            }

            if (!encontrado) {
                cout << "[Error] ID no encontrado en el catalogo.\n";
                pausarConsola();
                continue;
            }

            int cantActualEnCarrito = 0;
            for (const auto& item : carrito) {
                if (item.idProducto == idProd) {
                    cantActualEnCarrito += item.cantidad;
                }
            }

            if (cantActualEnCarrito + cant > encontrado->stock) {
                cout << "[Error] Stock insuficiente. Disponible: " << encontrado->stock
                     << " (ya tienes " << cantActualEnCarrito << " en carrito).\n";
                pausarConsola();
                continue;
            }

            bool yaEstaba = false;
            for (auto& item : carrito) {
                if (item.idProducto == idProd) {
                    item.cantidad += cant;
                    yaEstaba = true;
                    break;
                }
            }
            if (!yaEstaba) {
                carrito.push_back({encontrado->id, encontrado->nombre, encontrado->precio, cant});
            }

            cout << "Agregado correctamente. Subtotal actualizado: $"
                 << fixed << setprecision(2) << calcularSubtotalCarrito(carrito) << "\n";
            pausarConsola();

        } else if (opcion == 2) {
            if (carrito.empty()) {
                cout << "[Aviso] El carrito ya esta vacio.\n";
                pausarConsola();
                continue;
            }
            int idEliminar = leerEntero("Ingrese el ID del item a eliminar del carrito: ");
            bool eliminado = false;
            for (size_t i = 0; i < carrito.size(); ++i) {
                if (carrito[i].idProducto == idEliminar) {
                    carrito.erase(carrito.begin() + i);
                    eliminado = true;
                    cout << "Item eliminado del carrito.\n";
                    break;
                }
            }
            if (!eliminado) {
                cout << "[Error] No se encontro ese ID en el carrito.\n";
            }
            pausarConsola();

        } else if (opcion == 3) {
            if (carrito.empty()) {
                cout << "[Error] No puedes proceder al pago con el carrito vacio.\n";
                pausarConsola();
                continue;
            }
            moduloCobro(usuarioActual, productos, carrito);
            productos = cargarProductos();

        } else if (opcion == 4) {
            carrito.clear();
            cout << "Orden cancelada. Carrito vaciado.\n";
            pausarConsola();

        } else if (opcion == 5) {
            enVenta = false;
        } else {
            cout << "[Error] Opcion invalida.\n";
            pausarConsola();
        }
    }
}

// ==================== MODULO DE GERENTE ====================

void gestionEmpleados() {
    bool volver = false;
    while (!volver) {
        limpiarPantalla();
        vector<Empleado> empleados = cargarEmpleados();
        cout << "=== GESTION DE EMPLEADOS ===\n";
        cout << left << setw(8) << "ID" << setw(24) << "Nombre" << setw(14) << "Rol\n";
        cout << string(46, '-') << "\n";
        for (const auto& e : empleados) {
            cout << left << setw(8) << e.id << setw(24) << e.nombre << setw(14) << e.rol << "\n";
        }

        cout << "\n1. Alta (Agregar empleado)\n";
        cout << "2. Baja (Eliminar empleado)\n";
        cout << "3. Cambios (Editar empleado)\n";
        cout << "4. Regresar\n";
        int op = leerEntero("Opcion: ");

        if (op == 1) {
            int nuevoId = leerEntero("Nuevo ID: ");
            bool duplicado = false;
            for (const auto& e : empleados) {
                if (e.id == nuevoId) {
                    duplicado = true;
                    break;
                }
            }
            if (duplicado) {
                cout << "[Error] Ya existe un empleado con el ID " << nuevoId << ".\n";
                pausarConsola();
                continue;
            }
            cin.ignore(numeric_limits<streamsize>::max(), '\n');
            Empleado nuevo;
            nuevo.id = nuevoId;
            cout << "Nombre completo: ";
            getline(cin, nuevo.nombre);
            cout << "Rol (Gerente / Cajero): ";
            getline(cin, nuevo.rol);
            cout << "Contrasena: ";
            getline(cin, nuevo.password);

            empleados.push_back(nuevo);
            guardarEmpleados(empleados);
            cout << "Empleado agregado correctamente.\n";
            pausarConsola();

        } else if (op == 2) {
            int idBaja = leerEntero("ID del empleado a eliminar: ");
            bool borrado = false;
            for (size_t i = 0; i < empleados.size(); ++i) {
                if (empleados[i].id == idBaja) {
                    empleados.erase(empleados.begin() + i);
                    borrado = true;
                    break;
                }
            }
            if (borrado) {
                guardarEmpleados(empleados);
                cout << "Empleado eliminado.\n";
            } else {
                cout << "[Error] ID no encontrado.\n";
            }
            pausarConsola();

        } else if (op == 3) {
            int idEditar = leerEntero("ID del empleado a editar: ");
            bool hallado = false;
            for (auto& e : empleados) {
                if (e.id == idEditar) {
                    hallado = true;
                    cin.ignore(numeric_limits<streamsize>::max(), '\n');
                    cout << "Nuevo nombre (" << e.nombre << "): ";
                    string nombreTmp;
                    getline(cin, nombreTmp);
                    if (!trim(nombreTmp).empty()) e.nombre = trim(nombreTmp);

                    cout << "Nuevo rol (" << e.rol << "): ";
                    string rolTmp;
                    getline(cin, rolTmp);
                    if (!trim(rolTmp).empty()) e.rol = trim(rolTmp);

                    cout << "Nueva contrasena: ";
                    string passTmp;
                    getline(cin, passTmp);
                    if (!trim(passTmp).empty()) e.password = trim(passTmp);

                    guardarEmpleados(empleados);
                    cout << "Datos actualizados.\n";
                    break;
                }
            }
            if (!hallado) {
                cout << "[Error] ID no encontrado.\n";
            }
            pausarConsola();

        } else if (op == 4) {
            volver = true;
        }
    }
}

void gestionInventario() {
    limpiarPantalla();
    vector<Producto> productos = cargarProductos();
    mostrarCatalogo(productos);

    int idProd = leerEntero("Ingrese el ID del producto/servicio a modificar: ");
    for (auto& p : productos) {
        if (p.id == idProd) {
            cout << "1. Modificar precio (Actual: $" << fixed << setprecision(2) << p.precio << ")\n";
            cout << "2. Reabastecer stock (Actual: " << p.stock << ")\n";
            int op = leerEntero("Opcion: ");

            if (op == 1) {
                double nuevoPrecio = leerDouble("Nuevo precio ($): ");
                if (nuevoPrecio > 0) {
                    p.precio = nuevoPrecio;
                    guardarProductos(productos);
                    cout << "Precio actualizado.\n";
                } else {
                    cout << "[Error] El precio debe ser mayor a 0.\n";
                }
            } else if (op == 2) {
                int agregarStock = leerEntero("Cantidad a sumar al stock: ");
                if (agregarStock > 0) {
                    p.stock += agregarStock;
                    guardarProductos(productos);
                    cout << "Stock reabastecido. Nuevo stock: " << p.stock << "\n";
                } else {
                    cout << "[Error] La cantidad debe ser mayor a 0.\n";
                }
            }
            pausarConsola();
            return;
        }
    }
    cout << "[Error] Producto no encontrado.\n";
    pausarConsola();
}

void reporteVentas() {
    limpiarPantalla();
    vector<RegistroVenta> ventas = cargarHistorialVentas();
    cout << "=== REPORTE DE VENTAS ===\n";
    if (ventas.empty()) {
        cout << "No hay ventas registradas aun.\n";
        pausarConsola();
        return;
    }

    double totalGeneral = 0.0;
    cout << left << setw(18) << "Empleado"
         << setw(36) << "Productos / Servicios"
         << right << setw(12) << "Total\n";
    cout << string(66, '-') << "\n";
    for (const auto& v : ventas) {
        cout << left << setw(18) << v.empleado.substr(0, 17)
             << setw(36) << v.producto.substr(0, 35)
             << right << setw(12) << fixed << setprecision(2) << v.total << "\n";
        totalGeneral += v.total;
    }
    cout << string(66, '-') << "\n";
    cout << "Total acumulado en historial: $" << fixed << setprecision(2) << totalGeneral << "\n";
    pausarConsola();
}

void moduloGerente(const Empleado& usuarioActual) {
    bool regresar = false;
    while (!regresar) {
        limpiarPantalla();
        cout << "========================================\n";
        cout << "   MODULO DE GERENTE - " << usuarioActual.nombre << "\n";
        cout << "========================================\n";
        cout << "1. Gestion de Empleados (Alta / Baja / Cambios)\n";
        cout << "2. Gestion de Inventario (Precios y Stock)\n";
        cout << "3. Reporte de Ventas\n";
        cout << "4. Regresar al Menu Principal\n";

        int op = leerEntero("Seleccione una opcion: ");
        switch (op) {
            case 1: gestionEmpleados(); break;
            case 2: gestionInventario(); break;
            case 3: reporteVentas(); break;
            case 4: regresar = true; break;
            default:
                cout << "[Error] Opcion no valida.\n";
                pausarConsola();
                break;
        }
    }
}

// ==================== AUTENTICACION Y MENU PRINCIPAL ====================

bool iniciarSesion(Empleado& empleadoAutenticado) {
    vector<Empleado> empleados = cargarEmpleados();
    limpiarPantalla();
    cout << "========================================\n";
    cout << "     SISTEMA POS - PELUQUERIA MODELO    \n";
    cout << "           INICIO DE SESION             \n";
    cout << "========================================\n";

    int idIngresado = leerEntero("ID de empleado: ");
    string passIngresada;
    cout << "Contrasena: ";
    cin >> passIngresada;

    limpiarPantalla();

    for (const auto& emp : empleados) {
        if (emp.id == idIngresado && emp.password == passIngresada) {
            empleadoAutenticado = emp;
            return true;
        }
    }
    return false;
}

void menuPrincipal(const Empleado& usuario) {
    if (usuario.rol == "Cajero") {
        moduloVentas(usuario);
        return;
    }

    bool salir = false;
    while (!salir) {
        limpiarPantalla();
        cout << "========================================\n";
        cout << "  MENU PRINCIPAL | " << usuario.nombre << " (" << usuario.rol << ")\n";
        cout << "========================================\n";
        cout << "1. Modulo de Ventas\n";
        cout << "2. Modulo de Gerente (Administracion)\n";
        cout << "3. Cerrar sesion\n";

        int op = leerEntero("Seleccione una opcion: ");
        switch (op) {
            case 1:
                moduloVentas(usuario);
                break;
            case 2:
                moduloGerente(usuario);
                break;
            case 3:
                salir = true;
                break;
            default:
                cout << "[Error] Opcion invalida.\n";
                pausarConsola();
                break;
        }
    }
}

int main() {
    while (true) {
        Empleado actual;
        if (iniciarSesion(actual)) {
            cout << "Bienvenido/a, " << actual.nombre << " (" << actual.rol << ").\n";
            pausarConsola();
            menuPrincipal(actual);
        } else {
            cout << "[Error] Credenciales incorrectas. Verifique su ID y contrasena.\n";
            pausarConsola();
        }

        cout << "\nDesea iniciar sesion con otro usuario? (1 = Si, 0 = Salir del sistema): ";
        int continuar = leerEntero("");
        if (continuar == 0) {
            cout << "Hasta pronto!\n";
            break;
        }
    }
    return 0;
}
