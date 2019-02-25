import java.io.File;
import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.sql.SQLException;

public class Main4 {
    public static void main(String[] args) {
        try {
            f();
        } catch (Exception e) {

        }
        System.out.println(" продолжает");

    }

    private static void f() throws FileNotFoundException, SQLException {
        System.out.println("f0");
        int a=0;
        int b=1/a;
//
//
//
//        File file = new File("");
//        FileInputStream fis = new FileInputStream(file);

        g(1);
        System.out.println("f1");
    }
    //g != 1
    public static void g(int i){
        if(i==1){
            throw  new MyException();
        }
    }
}

