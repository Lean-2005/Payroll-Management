import java.io.*;
import java.net.*;
public class MyServer
{
    Run|Debug 
    public static void main(String[]args)
    {
      try {
        ServerSocket ss = new serverSocket(Port:6000);
        Socket s = ss.accept();
        Data InputStream dis= new Data InputStreamStream(s.getInputStream());
        String str = (string) dis.readUTF();
        System.out.println("Message =" = +str);
        ss.close;
      }  
      catch(Exception e) {
        System.out.println(e);
      }

    }
}