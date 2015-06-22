Hacer una excepción donde se la validación de una palabra tiene que estar en un rango mínimo de 4 caracteres y máximo 10 caracteres y si no salga la excepción de el rango.



###########################################################################
package tareaexcepcion;

public class ErrorRangoException extends Exception {
    public ErrorRangoException(){
    super("LA PALABRA INGRESADA DEBE ESTAR ENTRE 4 Y 10 CARACTERES!!!");    
    }
}



##########################################################################

package tareaexcepcion;

public class ProbarRango {

    public static void main(String[] args) {
        // TODO code application logic here
    int palabra [];
    System.out.println("vamos a validar palabra");
    try {
         ValidarRango.validar(palabra);
         System.out.println("Palabra correcta");
        
    }catch(ErrorRangoException ex){
            System.out.println(ex.getMessage());
    }catch(StringIndexOutOfBoundsException ex){
        System.out.println("Palabra incorrecta");
    }
  }   
}



########################################################################

package tareaexcepcion;

public class ValidarRango {

    public static void validar(int palabra) throws ErrorRangoException {
        if(palabra<4)throw new ErrorRangoException();
        
    }
    
}

########################################################################