# Gestor-de-archivo-
import java.io.BufferedWriter;
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.FileWriter;
import java.io.IOException;
import java.util.ArrayList;
import java.util.List;

/**
 * Clase encargada de guardar y leer archivos de texto.
 */
public class GestorDeArchivo {

    /**
     * Guarda el contenido en un archivo de texto con el nombre especificado.
     * @param nombreArchivo el nombre del archivo
     * @param contenido el contenido a escribir
     * @throws IOException si ocurre un error de escritura
     */
    public void guardar(String nombreArchivo, String contenido) throws IOException {
        try (BufferedWriter writer = new BufferedWriter(new FileWriter(nombreArchivo))) {
            writer.write(contenido);
        }
    }

    /**
     * Lee el contenido del archivo línea por línea.
     * @param nombreArchivo el nombre del archivo
     * @return lista de líneas leídas
     * @throws IOException si ocurre un error de lectura
     */
    public List<String> leer(String nombreArchivo) throws IOException {
        List<String> lineas = new ArrayList<>();
        try (BufferedReader reader = new BufferedReader(new FileReader(nombreArchivo))) {
            String linea;
            while ((linea = reader.readLine()) != null) {
                lineas.add(linea);
            }
        }
        return lineas;
    }
}
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;

/**
 * Clase que valida si un archivo no está vacío.
 */
public class ValidadorArchivo {

    /**
     * Verifica que el archivo no esté vacío.
     * @param nombreArchivo el nombre del archivo
     * @throws IOException si ocurre un error al leer el archivo
     * @throws ArchivoVacioException si el archivo está vacío
     */
    public void verificarNoVacio(String nombreArchivo) throws IOException, ArchivoVacioException {
        try (BufferedReader reader = new BufferedReader(new FileReader(nombreArchivo))) {
            if (reader.readLine() == null) {
                throw new ArchivoVacioException("El archivo " + nombreArchivo + " está vacío.");
            }
        }
    }
}
import java.io.IOException;
import java.util.List;

/**
 * Clase principal del programa.
 * Usa GestorDeArchivo para guardar, leer y validar contenido de archivos.
 */
public class Main {
    public static void main(String[] args) {
        String nombreArchivo = "archivo.txt";
        String contenido = "Primera línea\nSegunda línea\nTercera línea";

        GestorDeArchivo gestor = new GestorDeArchivo();
        ValidadorArchivo validador = new ValidadorArchivo();

        // Intentar guardar
        try {
            gestor.guardar(nombreArchivo, contenido);
            System.out.println("Contenido guardado con éxito.");
        } catch (IOException e) {
            System.err.println("Error al guardar el archivo:");
            e.printStackTrace();
            return; // Salir si hay error al guardar
        }

        // Intentar leer
        try {
            List<String> lineas = gestor.leer(nombreArchivo);
            System.out.println("Contenido del archivo:");
            for (String linea : lineas) {
                System.out.println(linea);
            }
        } catch (IOException e) {
            System.err.println("Error al leer el archivo:");
            e.printStackTrace();
        }

        // Verificar si está vacío
        try {
            validador.verificarNoVacio(nombreArchivo);
            System.out.println("El archivo NO está vacío.");
        } catch (ArchivoVacioException e) {
            System.err.println("Archivo vacío detectado:");
            e.printStackTrace();
        } catch (IOException e) {
            System.err.println("Error al acceder al archivo para validación:");
            e.printStackTrace();
        }
    }
}
