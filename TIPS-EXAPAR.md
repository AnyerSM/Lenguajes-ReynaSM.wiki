TIPS
DISEÑO DE DOS CLASES TIPO POJO----COMO LA DE NOMINA USUARIO (NO TIENEN MAIN)
UNA EXCEPCION
ARREGLOS
HERENCIA--------EJERCICIO
POLIMORFISMO----EJERCICIO

TRAER PARA EXAMEN LAPIZ, GOMA, SACAPUNTAS.(TRAER SACAPUNTAS ORIGINAL)


###################################################################################

package evaluacion;

public abstract class Examen { //para q no se cree un objeto a partir de ella x eso es abstracts
    private int calificacion;
    private float porcentaje;

    public int getCalificacion() {
        return calificacion;
    }

    public void setCalificacion(int calificacion) {
        this.calificacion = calificacion;
    }

    public float getPorcentaje() {
        return porcentaje;
    }

    public void setPorcentaje(float porcentaje) {
        this.porcentaje = porcentaje;
    }
}

#######################################################

package evaluacion;

/**
 *
 * @author T-107
 */
public class ExamenFinal extends Examen{
    
}
###########################################################

package evaluacion;

/**
 *
 * @author T-107
 */
public class ExamenParcial extends Examen{
    
}

###################################################

package evaluacion;

public class FindeCuatri {
    public static void main(String[] args) throws ExcepcionPorcentaje {
        //creamos un objeto vde tipo Examen Parcial
        
        ExamenParcial eParcial=new ExamenParcial();
        eParcial.setCalificacion(10);
        eParcial.setPorcentaje(0.4f);
        ExamenFinal eFinal =new ExamenFinal();
        eFinal.setCalificacion(10);
        eFinal.setPorcentaje(0.6f);
   //creamos el modelo
        ModeloEvaluacion modelo=new ModeloEvaluacion();
        System.out.println(modelo.evaluar(eParcial, eFinal));
  //  try{
    //    System.out.println(modelo.evaluar(eParcial, eFinal));
   // }
    }
}
//clase excepcion porcentajes
//revisar porcentajes que no revase el 100% con una excepcion

#####################################################

package evaluacion;

public class ModeloEvaluacion {
    
    public float evaluar(ExamenParcial cParcial, ExamenFinal cFinal) throws ExcepcionPorcentaje{
        float pParcial=cParcial.getPorcentaje();
        float pFinal=cFinal.getPorcentaje();
        if((pParcial+pFinal)!=1.0f)throw new ExcepcionPorcentaje();
       
        float calificacionFinal=cParcial.getCalificacion()*cParcial.getPorcentaje()+cFinal.getCalificacion()*cFinal.getPorcentaje(); 
return calificacionFinal;
   }
}

######################################################

package evaluacion;

public class ExcepcionPorcentaje extends Exception {
    public ExcepcionPorcentaje(){
        super("REVISA TUS PORCENTAJES PUES REVAZAN EL 100%");
    }
}

########################################################