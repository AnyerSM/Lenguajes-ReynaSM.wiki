violet java uml

EJERCICIO1:
CREAR LA CLASE Usuario CUYOS ATRIBUTOS SEAN 
nombre 
edad
email

NOTA: COMO ATRIBUTO TAMBIEN ESTA SU DIRECCION QUE ES UNA REFERENCIA A LA CLASE Direccion
CUYOS ATRIBUTOS SON:

calle String
numero
colonia
cp
municipio

MOSTRAR LA SOLUCION EN DIAGRAMA UML

EJERCICIO2: ENCAPSULAR AMBAS CLASES

EJERCICIO3: EN LA CLASE USUARIO AGREGAR EL CONSTRUCTOR POR DEFECTO
            EL CONSTRUCTOR QUE INICIALICE TODOS LOS ATRIBUTOS
            EL CONSTRUCTOR QUE INICIALICE EL CP
            EL CONSTRUCTOR QUE INICIALICE EL CP Y EL MUNICIPIO
EJERCICIO4: GENERAR UNA CLASE MAIN QUE SE LLAME Antro Y DENTRO DEL MODULO MAIN VAMOS A CREAR AL SIGUENTE USUARIO
            NOMBRE:JUAN
            EDAD:42
            EMAIL:JCAMPOS@GMAIL.COM
            CP:55130
            MUNICIPIO:ECATEPEC

########################################################################################################
EJERCICIO2: ENCAPSULAR AMBAS CLASES

package Encapsulacionrepaso;

public class Usuario {
  
   private String nombre;
   private int edad;
   private String email;
   private Direccion direccion;

    public String getNombre() {
        return nombre;
    }

    public void setNombre(String nombre) {
        this.nombre = nombre;
    }

    public int getEdad() {
        return edad;
    }

    public void setEdad(int edad) {
        this.edad = edad;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }

    public Direccion getDireccion() {
        return direccion;
    }

    public void setDireccion(Direccion direccion) {
        this.direccion = direccion;
    }
    
}

########################################################################################################
EJERCICIO2: ENCAPSULAR AMBAS CLASES

package Encapsulacionrepaso;

public class Direccion {
    
private String calle;
private int numero;
private String colonia;
private int cp;
private String municipio;

    public String getCalle() {
        return calle;
    }

    public void setCalle(String calle) {
        this.calle = calle;
    }

    public int getNumero() {
        return numero;
    }

    public void setNumero(int numero) {
        this.numero = numero;
    }

    public String getColonia() {
        return colonia;
    }

    public void setColonia(String colonia) {
        this.colonia = colonia;
    }

    public int getCp() {
        return cp;
    }

    public void setCp(int cp) {
        this.cp = cp;
    }

    public String getMunicipio() {
        return municipio;
    }

    public void setMunicipio(String municipio) {
        this.municipio = municipio;
    }

}

#####################################################################
EJERCICIO3: EN LA CLASE USUARIO AGREGAR EL CONSTRUCTOR POR DEFECTO

package Encapsulacionrepaso;

public class Usuario {
  
   private String nombre;
   private int edad;
   private String email;
   private Direccion direccion;

 ----  public Usuario(){
 ----      //constructor por defecto
 ----  }
   
    public String getNombre() {
        return nombre;
    }

    public void setNombre(String nombre) {
        this.nombre = nombre;
    }

    public int getEdad() {
        return edad;
    }

    public void setEdad(int edad) {
        this.edad = edad;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }

    public Direccion getDireccion() {
        return direccion;
    }

    public void setDireccion(Direccion direccion) {
        this.direccion = direccion;
    }  
}


#######################################################################
 EL CONSTRUCTOR QUE INICIALICE TODOS LOS ATRIBUTOS

package Encapsulacionrepaso;

public class Usuario {
  
   private String nombre;
   private int edad;
   private String email;
   private Direccion direccion;

   public Usuario(){
       //constructor por defecto
   }
   
  --- public Usuario(String nombre, int edad, String email, Direccion direccion){
     ---  this.nombre=nombre;//el atributo se va ainicializar al valor que le vas a dar
     ---  this.edad=edad; 
     ---  this.email=email;
      --- this.direccion=direccion;
   }
   
   
    public String getNombre() {
        return nombre;
    }

    public void setNombre(String nombre) {
        this.nombre = nombre;
    }

    public int getEdad() {
        return edad;
    }

    public void setEdad(int edad) {
        this.edad = edad;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }

    public Direccion getDireccion() {
        return direccion;
    }

    public void setDireccion(Direccion direccion) {
        this.direccion = direccion;
    }  
}

##########################################################################
package Encapsulacionrepaso;

public class Direccion {
    
private String calle;
private int numero;
private String colonia;
private int cp;
private String municipio;

public Direccion(){
    //constructor por defecto
}

public Direccion(int cp){
    this.cp=cp;
}

    public String getCalle() {
        return calle;
    }

    public void setCalle(String calle) {
        this.calle = calle;
    }

    public int getNumero() {
        return numero;
    }

    public void setNumero(int numero) {
        this.numero = numero;
    }

    public String getColonia() {
        return colonia;
    }

    public void setColonia(String colonia) {
        this.colonia = colonia;
    }

    public int getCp() {
        return cp;
    }

    public void setCp(int cp) {
        this.cp = cp;
    }

    public String getMunicipio() {
        return municipio;
    }

    public void setMunicipio(String municipio) {
        this.municipio = municipio;
    }
}
#########################################################################
package Encapsulacionrepaso;

public class Direccion {
    
private String calle;
private int numero;
private String colonia;
private int cp;
private String municipio;

public Direccion(){
    //constructor por defecto
}

public Direccion(int cp, String municipio){
    this.cp=cp;
    this.municipio=municipio;
}

    public String getCalle() {
        return calle;
    }

    public void setCalle(String calle) {
        this.calle = calle;
    }

    public int getNumero() {
        return numero;
    }

    public void setNumero(int numero) {
        this.numero = numero;
    }

    public String getColonia() {
        return colonia;
    }

    public void setColonia(String colonia) {
        this.colonia = colonia;
    }

    public int getCp() {
        return cp;
    }

    public void setCp(int cp) {
        this.cp = cp;
    }

    public String getMunicipio() {
        return municipio;
    }

    public void setMunicipio(String municipio) {
        this.municipio = municipio;
    }
}

#########################################################################
EJERCICIO4: GENERAR UNA CLASE MAIN QUE SE LLAME Antro Y DENTRO DEL MODULO MAIN VAMOS A CREAR AL SIGUENTE USUARIO
            NOMBRE:JUAN
            EDAD:42
            EMAIL:JCAMPOS@GMAIL.COM
            CP:55130
            MUNICIPIO:ECATEPEC

package Encapsulacionrepaso;

public class Antro {

    public static void main(String[] args) {
        // TODO code application logic here
   
    // Direccion d1=new Direccion(55130,"Ecatepec"); 
       Usuario u=new Usuario("Juan",42,"jcampos@gmail.com",new Direccion(55130,"Ecatepec"));
        System.out.println(u.getDireccion().getMunicipio()); 
//invocacion de metodos por cadena preimero get direccion por la clase y municipio que es lo
//q se necesita como escalonsubir sin saltar sino uno por uno
    }
}

######################################################################
