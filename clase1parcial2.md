package Collections;

public class Usuario {
    
    private String nombre;
     private int edad;
     private String email;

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

    public Usuario(String nombre, int edad, String email) {
        this.nombre = nombre;
        this.edad = edad;
        this.email = email;
    }
                  
}

/////////////////////////////////////////////////////////////

package Collections;

import java.util.ArrayList;
import java.util.List;

public class GeneradorDeUsuarios {
  
    private List<Usuario> usuarios; //listas genericas, solo se agregan objetos de tipo usuario

    public GeneradorDeUsuarios(){
    Usuario u1=new Usuario("juan", 42, "jc@gmail.com");
    Usuario u2=new Usuario("Ana", 22, "ana@outlook.com");
    Usuario u3=new Usuario("Pedro", 33, "peter@yahoo.com");
    
    usuarios=new ArrayList<Usuario>();
    }
    public List<Usuario> getUsuarios() {
        return usuarios;
    }

    public void setUsuarios(List<Usuario> usuarios) {
        this.usuarios = usuarios;
    }    
}