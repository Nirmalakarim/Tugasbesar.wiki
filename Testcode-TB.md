Nama Kelompok TB PBO Java :	

Nirmala Rizka Karim        (201410370311015)
Dini Saputri Yanianti        (201410370311005)
Rachmadani Dwi AP         (201410370311010)


Ruangkelas
import java.util.Scanner;

abstract public class Ruangkelas{ //induk class abstrack dan inheritance
 Scanner scan = new Scanner(System.in); //
    //enkapsulasi
    private String Username;
    private String pasword;
    private int kondisisteker;
    private int kondisikabelLCD;
    private int posisikabelLCD;
    private int kondisilampu;
    private int posisilampu;
    private int kondisikipasangin;
    private int posisikipasangin;
    private int kondisiAC;
    private int posisiAC;
    private int bandwidth;
    private int kondisiCCTV;
    private int kebisingan;
    private int bau;
    private int kebocoran;
    private int keausan;
    private int kerusakan;
    private int kekokohan;
    private int kunci_pintu;
    private int kunci_jendela;
    private int bahaya;
    private int lantai;
    private int dinding;
    private int atap;
    private int pintu;
    private int jendela;
    private int sirkulasi_udara;
    private String kondisi;
    int a;
    int b;
    
    public Ruangkelas(String kondisi) {//Konstraktor
        this.kondisi = kondisi;
    }

    public String getKondisi() {
        return kondisi;
    }
    public String getUsername() {
        return Username;
    }

    public void setUsername(String Username) {
        this.Username = Username;
    }

    public String getPasword() {
        return pasword;
    }

    public void setPasword(String pasword) {
        this.pasword = pasword;
    }
    
    public void setFasilitas (int kondisisteker, int kondisikabelLCD, int kondisilampu, int kondisikipasangin, int kondisiAC, int kondisiCCTV){    //overload
        this.kondisisteker=kondisisteker;
        this.kondisikabelLCD=kondisikabelLCD;
        this.kondisilampu= kondisilampu;
        this.kondisikipasangin=kondisikipasangin;
        this.kondisiAC=kondisiAC;
        this.kondisiCCTV=kondisiCCTV;
    }

    public int getKondisisteker() {
        return kondisisteker;
    }

    public int getKondisikabelLCD() {
        return kondisikabelLCD;
    }

    public int getKondisilampu() {
        return kondisilampu;
    }

    public int getKondisikipasangin() {
        return kondisikipasangin;
    }

    public int getKondisiAC() {
        return kondisiAC;
    }

    public int getKondisiCCTV() {
        return kondisiCCTV;
    }
    
    public void setFasilitas (int posisikabelLCD, int posisilampu, int posisikipasangin, int posisiAC){ //overload
        this.posisikabelLCD=posisikabelLCD;
        this.posisilampu=posisilampu;
        this.posisikipasangin=posisikipasangin;
        this.posisiAC=posisiAC;
    }

    public int getPosisikabelLCD() {
        return posisikabelLCD;
    }

    public int getPosisilampu() {
        return posisilampu;
    }

    public int getPosisikipasangin() {
        return posisikipasangin;
    }

    public int getPosisiAC() {
        return posisiAC;
    }
    
    public void setFasilitas(String username, String pasword){
        this.Username=username;
        this.pasword=pasword;
    }
    
    public void setKondisiLingkungan(int lantai, int dinding, int atap, int pintu, int jendela){ //overloading
        this.atap=atap;
        this.dinding=dinding;
        this.lantai=lantai;
        this.jendela=jendela;
        this.pintu=pintu;
    }

    public int getLantai() {
        return lantai;
    }

    public int getDinding() {
        return dinding;
    }

    public int getAtap() {
        return atap;
    }

    public int getPintu() {
        return pintu;
    }

    public int getJendela() {
        return jendela;
    }
    
    public void setKondisiLingkungan(int sirkulasi_udara){
        this.sirkulasi_udara=sirkulasi_udara;
    }

    public int getSirkulasi_udara() {
        return sirkulasi_udara;
    }
    
    public void setKondisiKenyamanan(int kebisingan, int bau, int kebocoran, int kerusakan, int keausan){   //overload
        this.kebisingan=kebisingan;
        this.bau=bau;
        this.kebocoran=kebocoran;
        this.kerusakan=kerusakan;
        this.keausan=keausan;
    }

    public int getKebisingan() {
        return kebisingan;
    }

    public int getBau() {
        return bau;
    }

    public int getKebocoran() {
        return kebocoran;
    }

    public int getKeausan() {
        return keausan;
    }

    public int getKerusakan() {
        return kerusakan;
    }
    
    public void setKondisiKenyamanan(int kekokohan, int kunci_pintu, int kunci_jendela, int bahaya){ //overload
        this.kekokohan=kekokohan;
        this.kunci_pintu=kunci_pintu;
        this.kunci_jendela=kunci_jendela;
        this.bahaya=bahaya;
    }

    public int getKekokohan() {
        return kekokohan;
    }

    public int getKunci_pintu() {
        return kunci_pintu;
    }

    public int getKunci_jendela() {
        return kunci_jendela;
    }

    public int getBahaya() {
        return bahaya;
    }

    //abstract 
    abstract void deklarasi1();
    
    String string1 (){
        String pilih;
        if(a==b){
            pilih = "sesuai";
        }else{
            pilih="tidak sesuai";
        }
        return pilih;
    }
    String string2 (){
        String pilih;
        if(a==b){
            pilih = "sesuai";
        }else{
            pilih="tidak sesuai";
        }
        return pilih;
    }
    String string3 (){
        String pilih;
        if (a==b){
            pilih="sesuai";
        }else {
            pilih="tidak sesuai";
        }
        return pilih;
    }
    String string4 (){
        String pilih;
        if(a==b){
            pilih = "sesuai";
        }else{
            pilih="tidak sesuai";
        }
        return pilih;
    }
    String string5 (){
        String pilih;
        if(a==b){
            pilih = "sesuai";
        }else{
            pilih="tidak sesuai";
        }
        return pilih;
    }
    String string6 (){
        String pilih;
        if(a==b){
            pilih = "sesuai";
        }else{
            pilih="tidak sesuai";
        }
        return pilih;
    }
    String string7 (){
        String pilih;
        if(a==b){
            pilih = "sesuai";
        }else{
            pilih="tidak sesuai";
        }
        return pilih;
    }
}

Input_identitas
import java.io.Serializable;

public class Input_identitas implements Serializable{ //sebagai Serialz dari saving objek dan inputan identitas kondisi
    private String Nama_ruang;
    private String Lokasi_ruang;
    private String Prodi;
    private int Panjang_ruang;
    private int Lebar_ruang;
    private int Jumlah_kursi;
    private int Jumlah_meja;
    private int Jumlah_jendela;
    private int jumlah_pintu;

    public String getNama_ruang() {
        return Nama_ruang;
    }

    public void setNama_ruang(String Nama_ruang) {
        this.Nama_ruang = Nama_ruang;
    }

    public String getLokasi_ruang() {
        return Lokasi_ruang;
    }

    public void setLokasi_ruang(String Lokasi_ruang) {
        this.Lokasi_ruang = Lokasi_ruang;
    }

    public String getProdi() {
        return Prodi;
    }

    public void setProdi(String Prodi) {
        this.Prodi = Prodi;
    }

    public int getPanjang_ruang() {
        return Panjang_ruang;
    }

    public void setPanjang_ruang(int Panjang_ruang) {
        this.Panjang_ruang = Panjang_ruang;
    }

    public int getLebar_ruang() {
        return Lebar_ruang;
    }

    public void setLebar_ruang(int Lebar_ruang) {
        this.Lebar_ruang = Lebar_ruang;
    }

    public int getJumlah_kursi() {
        return Jumlah_kursi;
    }

    public void setJumlah_kursi(int Jumlah_kursi) {
        this.Jumlah_kursi = Jumlah_kursi;
    }

    public int getJumlah_meja() {
        return Jumlah_meja;
    }

    public void setJumlah_meja(int Jumlah_meja) {
        this.Jumlah_meja = Jumlah_meja;
    }

    public int getJumlah_jendela() {
        return Jumlah_jendela;
    }

    public void setJumlah_jendela(int Jumlah_jendela) {
        this.Jumlah_jendela = Jumlah_jendela;
    }

    public int getJumlah_pintu() {
        return jumlah_pintu;
    }

    public void setJumlah_pintu(int jumlah_pintu) {
        this.jumlah_pintu = jumlah_pintu;
    } 
}
  
Identitas_kondisi
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import java.io.ObjectInputStream;
import java.io.ObjectOutputStream;
import java.util.logging.Level;
import java.util.logging.Logger;

public class Identitas_Kondisi extends Ruangkelas implements Deklarasi{  //anak dari Ruangkelas dan interface method
    Input_identitas test = new Input_identitas();
    public Identitas_Kondisi(String kondisi) {
        super(kondisi);
    }
    @Override
    void deklarasi1() {
        System.out.println(getKondisi());
        System.out.print("Masukan nama ruang :");
        test.setNama_ruang(scan.next());
        System.out.print("Masukan lokasi ruang :");
        test.setLokasi_ruang(scan.next());
        System.out.print("Masukan Jurusan anda :");
        test.setProdi(scan.next());
        
        System.out.println("================== \n");
        System.out.println("Nama ruang : "+test.getNama_ruang());
        System.out.println("Lokasi Ruang : "+test.getLokasi_ruang());
        System.out.println("Jurusan : "+test.getProdi());
        System.out.println("");
        
        try(FileOutputStream fs = new FileOutputStream("data.txt")){
                ObjectOutputStream ob = new ObjectOutputStream(fs);
                ob.writeObject(test);
                ob.close();
            }catch(IOException e){
                e.printStackTrace();
            }
        
            try (FileInputStream fs = new FileInputStream("data.txt")){
                ObjectInputStream ib = new ObjectInputStream(fs);
                Input_identitas id = (Input_identitas) ib.readObject();
                System.out.println("Nama Ruang "+id.getNama_ruang());
                System.out.println("Lokasi Ruang "+id.getLokasi_ruang());
                System.out.println("Jurusan "+id.getProdi());
                ib.close();
            } catch (ClassNotFoundException ex) {
                Logger.getLogger(Identitas_Kondisi.class.getName()).log(Level.SEVERE, null, ex);
            }catch(IOException e){
                e.printStackTrace();
            }
    }

    @Override
    public void deklarasi2() {
        System.out.println(getKondisi());
        System.out.println("A. Masukan panjang ruang ");
        System.out.print("Jawab :");
        test.setPanjang_ruang(scan.nextInt());
        System.out.println("B. Masukan lebar ruang ");
        System.out.print("Jawab :");
        test.setLebar_ruang(scan.nextInt());
        System.out.println("C. Luas : "+luas());
        System.out.println("D. Bentuk : "+bentuk());
        System.out.println("E. Masukan jumlah kursi");
        System.out.print("Jawab :");
        test.setJumlah_kursi(scan.nextInt());
        System.out.println("F. Rasio : "+rasio());
        System.out.println("Rasio : "+Analisis_rasio());
        System.out.println("G. Masukan jumlah pintu ");
        System.out.print("Jawab :");
        test.setJumlah_pintu(scan.nextInt());
        System.out.println("H. Masukan jumlah jendela");
        System.out.print("Jawab : ");
        test.setJumlah_jendela(scan.nextInt());
        System.out.println("Jumlah pintu dan jendela :"+analisisPintuDanJendela());
        System.out.println("");
        try(FileOutputStream fs = new FileOutputStream("data.txt")){
                ObjectOutputStream ob = new ObjectOutputStream(fs);
                ob.writeObject(test);
                ob.close();
            }catch(IOException e){
                e.printStackTrace();
            }
        
            try (FileInputStream fs = new FileInputStream("data.txt")){
                ObjectInputStream ib = new ObjectInputStream(fs);
                Input_identitas id = (Input_identitas) ib.readObject();
                System.out.println("Panjang ruang "+id.getPanjang_ruang());
                System.out.println("Lebar ruang"+id.getLebar_ruang());
                System.out.println("Jumlah kursi "+id.getJumlah_kursi());
                System.out.println("Jumlah pintu "+id.getJumlah_pintu());
                System.out.println("Jumlah jendela "+id.getJumlah_jendela());
                ib.close();
            } catch (ClassNotFoundException ex) {
                Logger.getLogger(Identitas_Kondisi.class.getName()).log(Level.SEVERE, null, ex);
            }catch(IOException e){
                e.printStackTrace();
            }
    }

    
    
    double luas (){        
        return test.getPanjang_ruang()*test.getLebar_ruang();
    }
    String bentuk(){
        String pilih;
        if(test.getPanjang_ruang()!=luas()){
            pilih="persegi panjang dan sesuai";
        } else{
            pilih="bukan persegi panjang";
        }
        return pilih;
    }
    
    double rasio(){
        return luas()/test.getJumlah_kursi();        
    }
    String analisisPintuDanJendela(){
        String satu;
                if(test.getJumlah_pintu() >=2&&test.getJumlah_jendela()>=1){
                    satu="sesuai";
                }
                else{
                    satu="Tidak sesuai";
                }
                return satu;
    }
    String Analisis_rasio(){
        String pilih;
        if(rasio()>=0.5){
            pilih="sesuai";
        }else {
            pilih="tidak sesuai";
        }
        return pilih;
    }
}

Deklarasi_kondisi
public class Deklarasi_kondisi {  //untuk menampilkan kondisi dari identitas kelas
    void deklarasi(){
        identitas (new Identitas_Kondisi("Tahap Identitas Kelas"));
        kondisi (new Identitas_Kondisi("Tahap Kondisi Kelas"));
    }
    public void identitas(Identitas_Kondisi test) {
        test.deklarasi1();
       
    }
    public void kondisi(Identitas_Kondisi test) {
        test.deklarasi2();
    }
}

Input_fasilitas
import java.io.Serializable;

public class Input_Fasilitas implements Serializable{ // sebagai Serialz dari saving objek dan inputan fasilitas

    private int pilih_kondisisteker;
    private int pilih_kondisilampu;
    private int pilih_kondisikabel;
    private int pilih_kondisikipas;
    private int pilih_kondisiac;
    private int pilih_kondisicctv;
    private int pilih_posisikabel;
    private int pilih_posisilampu;
    private int pilih_posisikipas;
    private int pilih_posisiac;
    private String pilih_username;
    private String pilih_pasword;
    private int Jumlahsteker;
    private int jumlahkabelLCD;
    private int jumlahlampu;
    private int jumlahkipasangin;
    private int jumlahAC;
    private int jumlahCCTV;
    private int posisisteker;
    private int posisiCCTV;
    private int SSID;
    
    public int getPilih_kondisisteker() {
        return pilih_kondisisteker;
    }

    public void setPilih_kondisisteker(int pilih_kondisisteker) {
        this.pilih_kondisisteker = pilih_kondisisteker;
    }

    public int getPilih_kondisilampu() {
        return pilih_kondisilampu;
    }

    public void setPilih_kondisilampu(int pilih_kondisilampu) {
        this.pilih_kondisilampu = pilih_kondisilampu;
    }

    public int getPilih_kondisikabel() {
        return pilih_kondisikabel;
    }

    public void setPilih_kondisikabel(int pilih_kondisikabel) {
        this.pilih_kondisikabel = pilih_kondisikabel;
    }

    public int getPilih_kondisikipas() {
        return pilih_kondisikipas;
    }

    public void setPilih_kondisikipas(int pilih_kondisikipas) {
        this.pilih_kondisikipas = pilih_kondisikipas;
    }

    public int getPilih_kondisiac() {
        return pilih_kondisiac;
    }

    public void setPilih_kondisiac(int pilih_kondisiac) {
        this.pilih_kondisiac = pilih_kondisiac;
    }

    public int getPilih_kondisicctv() {
        return pilih_kondisicctv;
    }

    public void setPilih_kondisicctv(int pilih_kondisicctv) {
        this.pilih_kondisicctv = pilih_kondisicctv;
    }

    public int getPilih_posisikabel() {
        return pilih_posisikabel;
    }

    public void setPilih_posisikabel(int pilih_posisikabel) {
        this.pilih_posisikabel = pilih_posisikabel;
    }

    public int getPilih_posisilampu() {
        return pilih_posisilampu;
    }

    public void setPilih_posisilampu(int pilih_posisilampu) {
        this.pilih_posisilampu = pilih_posisilampu;
    }

    public int getPilih_posisikipas() {
        return pilih_posisikipas;
    }

    public void setPilih_posisikipas(int pilih_posisikipas) {
        this.pilih_posisikipas = pilih_posisikipas;
    }

    public int getPilih_posisiac() {
        return pilih_posisiac;
    }

    public void setPilih_posisiac(int pilih_posisiac) {
        this.pilih_posisiac = pilih_posisiac;
    }

    public String getPilih_username() {
        return pilih_username;
    }

    public void setPilih_username(String pilih_username) {
        this.pilih_username = pilih_username;
    }

    public String getPilih_pasword() {
        return pilih_pasword;
    }

    public void setPilih_pasword(String pilih_pasword) {
        this.pilih_pasword = pilih_pasword;
    }

    public int getJumlahsteker() {
        return Jumlahsteker;
    }

    public void setJumlahsteker(int Jumlahsteker) {
        this.Jumlahsteker = Jumlahsteker;
    }

    public int getJumlahkabelLCD() {
        return jumlahkabelLCD;
    }

    public void setJumlahkabelLCD(int jumlahkabelLCD) {
        this.jumlahkabelLCD = jumlahkabelLCD;
    }

    public int getJumlahlampu() {
        return jumlahlampu;
    }

    public void setJumlahlampu(int jumlahlampu) {
        this.jumlahlampu = jumlahlampu;
    }

    public int getJumlahkipasangin() {
        return jumlahkipasangin;
    }

    public void setJumlahkipasangin(int jumlahkipasangin) {
        this.jumlahkipasangin = jumlahkipasangin;
    }

    public int getJumlahAC() {
        return jumlahAC;
    }

    public void setJumlahAC(int jumlahAC) {
        this.jumlahAC = jumlahAC;
    }

    public int getJumlahCCTV() {
        return jumlahCCTV;
    }

    public void setJumlahCCTV(int jumlahCCTV) {
        this.jumlahCCTV = jumlahCCTV;
    }

    public int getPosisisteker() {
        return posisisteker;
    }

    public void setPosisisteker(int posisisteker) {
        this.posisisteker = posisisteker;
    }

    public int getPosisiCCTV() {
        return posisiCCTV;
    }

    public void setPosisiCCTV(int posisiCCTV) {
        this.posisiCCTV = posisiCCTV;
    }

    public int getSSID() {
        return SSID;
    }

    public void setSSID(int SSID) {
        this.SSID = SSID;
    }  
}

Fasilitas
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import java.io.ObjectInputStream;
import java.io.ObjectOutputStream;
import java.util.logging.Level;
import java.util.logging.Logger;


public class Fasilitas extends Ruangkelas implements Deklarasi{ // anak dari Ruangkelas dan interface method

    Input_Fasilitas test = new Input_Fasilitas();
    public Fasilitas(String kondisi) {
        super(kondisi);
    }

    @Override
    void deklarasi1() {
        setFasilitas("TugasBesar", "java");
        setFasilitas(2, 3, 3, 1);
        setFasilitas(1, 1, 1, 1, 1, 1);
        System.out.println(getKondisi());
        System.out.println("A. Berapa Jumlah Steker");
        System.out.print("Jawab :");
        test.setJumlahsteker(scan.nextInt());
        System.out.println("Jumlah steker :"+JumlahSteker());
        System.out.println("B. Bagaimana Kondisi steker");
        System.out.println("1. Baik");
        System.out.println("2. Buruk");
        System.out.print("Jawab :");
        test.setPilih_kondisisteker(scan.nextInt());
        System.out.println("Kondisi steker :"+string1());
        System.out.println("C. Dimana posisi steker");
        System.out.println("1. pojok ruangan ");
        System.out.println("2. dekat dosen");
        System.out.println("3. atap");
        System.out.print("Jawab :");
        test.setPosisisteker(scan.nextInt());
        System.out.print("dan ");
        test.setPosisisteker(scan.nextInt());
        System.out.println("Posisi steker "+posisiSteker());
        
        System.out.println("D. Berapa Jumlah Kabel LCD");
        System.out.print("Jawab :");
        test.setJumlahkabelLCD(scan.nextInt());
        System.out.println("Jumlah kabel LCD :"+JumlahKabelLCD());
        System.out.println("E. Bagaimana Kondisi Kabel LCD");
        System.out.println("1. Berfungsi");
        System.out.println("2. Tidak Berfungsi");
        System.out.print("Jawab :");
        test.setPilih_kondisikabel(scan.nextInt());
        System.out.println("Kondisi Kabel LCD :"+string2());
        System.out.println("F. Dimana posisi Kabel LCD");
        System.out.println("1. pojok ruangan ");
        System.out.println("2. dekat dosen");
        System.out.println("3. atap");
        System.out.print("Jawab :");
        test.setPilih_posisikabel(scan.nextInt());
        System.out.println("Posisi Kabel LCD "+PosisiKabelLCD());
        
        System.out.println("G. Berapa Jumlah Lampu");
        System.out.print("Jawab :");
        test.setJumlahlampu(scan.nextInt());
        System.out.println("Jumlah Lampu :"+JumlahLampu());
        System.out.println("H. Bagaimana Kondisi Lampu");
        System.out.println("1. Baik");
        System.out.println("2. Buruk");
        System.out.print("Jawab :");
        test.setPilih_kondisilampu(scan.nextInt());
        System.out.println("Kondisi Lampu :"+string3());
        System.out.println("I. Dimana posisi Lampu");
        System.out.println("1. pojok ruangan ");
        System.out.println("2. dekat dosen");
        System.out.println("3. atap ruangan");
        System.out.print("Jawab :");
        test.setPilih_posisilampu(scan.nextInt());
        System.out.println("Posisi Lampu :"+PosisiLampu());
        
        System.out.println("J. Berapa Jumlah Kipas Angin");
        System.out.print("Jawab :");
        test.setJumlahkipasangin(scan.nextInt());
        System.out.println("Jumlah Kipas Angin :"+JumlahKipasAngin());
        System.out.println("K. Bagaimana Kondisi Kipas Angin");
        System.out.println("1. Baik");
        System.out.println("2. Buruk");
        System.out.print("Jawab :");
        test.setPilih_kondisikipas(scan.nextInt());
        System.out.println("Kondisi Kipas Angin :"+string4());
        System.out.println("L. Dimana posisi Kipas Angin");
        System.out.println("1. pojok ruangan ");
        System.out.println("2. dekat dosen");
        System.out.println("3. atap ruangan");
        System.out.print("Jawab :");
        test.setPilih_posisikipas(scan.nextInt());
        System.out.println("Posisi Kipas Angin :"+PosisiKipasAngin());
        
        System.out.println("M. Berapa Jumlah AC");
        System.out.print("Jawab :");
        test.setJumlahAC(scan.nextInt());
        System.out.println("Jumlah AC :"+JumlahAC());
        System.out.println("N. Bagaimana Kondisi AC");
        System.out.println("1. Baik");
        System.out.println("2. Buruk");
        System.out.print("Jawab :");
        test.setPilih_kondisiac(scan.nextInt());
        System.out.println("Kondisi AC :"+string5());
        System.out.println("O. Dimana posisi AC");
        System.out.println("1. Belakang ");
        System.out.println("2. Atap");
        System.out.println("3. Depan");
        System.out.print("Jawab :");
        test.setPilih_posisiac(scan.nextInt());
        System.out.println("Posisi AC :"+PosisiAC());
        
        System.out.println("P. Silahkan pilih SSID");
        System.out.println("1. UMM Hotspot");
        System.out.println("2. RiaJenaka");
        System.out.println("3. Otoy");
        System.out.print("Jawab :");
        test.setSSID(scan.nextInt());
        System.out.println("SSID :"+SSID());
        System.out.println("Q. Silahkan Login");
        System.out.print("Username :");
        test.setPilih_username(scan.next());
        System.out.print("Pasword");
        test.setPilih_pasword(scan.next());
        System.out.println("username :"+loginusername());
        System.out.println("Pasword :"+loginpasword());
        
        System.out.println("G. Berapa Jumlah CCTV");
        System.out.print("Jawab :");
        test.setJumlahCCTV(scan.nextInt());
        System.out.println("Jumlah CCTV :"+JumlahCCTV());
        System.out.println("H. Bagaimana Kondisi CCTV");
        System.out.println("1. Baik");
        System.out.println("2. Buruk");
        System.out.print("Jawab :");
        test.setPilih_kondisicctv(scan.nextInt());
        System.out.println("Kondisi CCTV :"+string6());
        System.out.println("I. Dimana posisi CCTV");
        System.out.println("1. Belakang ");
        System.out.println("2. Samping");
        System.out.println("3. Depan");
        System.out.print("Jawab :");
        test.setPosisiCCTV(scan.nextInt());
        System.out.println("Posisi CCTV :"+PosisiCCTV());
        try(FileOutputStream fs = new FileOutputStream("data.txt")){
                ObjectOutputStream ob = new ObjectOutputStream(fs);
                ob.writeObject(test);
                ob.close();
            }catch(IOException e){
                e.printStackTrace();
            }
        
            try (FileInputStream fs = new FileInputStream("data.txt")){
                ObjectInputStream ib = new ObjectInputStream(fs);
                Input_Fasilitas inf = (Input_Fasilitas) ib.readObject();
                System.out.println("Jumlah steker "+inf.getJumlahsteker());
                System.out.println("kondisi steker "+inf.getPilih_kondisisteker());
                System.out.println("posisi steker "+inf.getPosisisteker());
                System.out.println("Jumlah kabel lcd "+inf.getJumlahkabelLCD());
                System.out.println("kondisi kabel lcd "+inf.getPilih_kondisikabel());
                System.out.println("posisi kabel lcd "+inf.getPilih_posisikabel());
                System.out.println("Jumlah lampu "+inf.getJumlahlampu());
                System.out.println("kondisi lampu "+inf.getPilih_kondisilampu());
                System.out.println("posisi lampu "+inf.getPilih_posisilampu());
                System.out.println("Jumlah kipas angin "+inf.getJumlahkipasangin());
                System.out.println("kondisi kipas angin "+inf.getPilih_kondisikipas());
                System.out.println("posisi kipas angin "+inf.getPilih_posisikipas());
                System.out.println("Jumlah AC "+inf.getJumlahAC());
                System.out.println("kondisi AC "+inf.getPilih_kondisiac());
                System.out.println("posisi AC "+inf.getPilih_posisiac());
                System.out.println("SSID "+inf.getSSID());
                System.out.println("Username "+inf.getPilih_username());
                System.out.println("Pasword "+inf.getPilih_pasword());
                System.out.println("Jumlah CCTV "+inf.getJumlahCCTV());
                System.out.println("kondisi CCTV "+inf.getPilih_kondisicctv());
                System.out.println("posisi CCTV "+inf.getPilih_kondisicctv());
                ib.close();
            } catch (ClassNotFoundException ex) {
                Logger.getLogger(Fasilitas.class.getName()).log(Level.SEVERE, null, ex);
            }catch(IOException e){
                e.printStackTrace();
            }
        
    }

    @Override
    public void deklarasi2() {
        
    }

    @Override
    String string1() {
        a=test.getPilih_kondisisteker();
        b=getKondisisteker();
        return super.string1();
    }

    @Override
    String string2() {
        a=test.getPilih_kondisikabel();
        b=getKondisikabelLCD();
        return super.string2();
    }

    @Override
    String string3() {
        a=test.getPilih_kondisilampu();
        b=getKondisilampu();
        return super.string3();
    }

    @Override
    String string4() {
        a=test.getPilih_kondisikipas();
        b=getKondisikipasangin();
        return super.string4();
    }

    @Override
    String string5() {
        a=test.getPilih_kondisiac();
        b=getKondisiAC();
        return super.string5();
    }

    @Override
    String string6() {
        a=test.getPilih_kondisicctv();
        b=getKondisiCCTV();
        return super.string6();
    }
    
    String JumlahSteker (){
        String pilih ;
        if(test.getJumlahsteker()>=4){
            pilih="sesuai";
        }else{
            pilih="tidak sesuai";
        }
        return pilih;
    }
    
    String posisiSteker (){
        String pilih ;
        if(test.getPosisisteker()>=1&&test.getPosisisteker()<=2){
            pilih="sesuai";
        }else{
            pilih="tidak sesuai";
        }
        return pilih;
    }
    String JumlahKabelLCD(){
        String pilih;
        if(test.getJumlahkabelLCD()>=1){
            pilih="sesuai";
        }else{
            pilih="tidak sesuai";
        }
        return pilih;
    }
    String PosisiKabelLCD(){
        String pilih;
        if(test.getPilih_posisikabel()==getPosisikabelLCD()){
            pilih="sesuai";
        }else{
            pilih="tidak sesuai";
        }
        return pilih;
    }
    String JumlahLampu(){
        String pilih;
        if(test.getJumlahlampu()>=18){
            pilih="sesuai";
        }else{
            pilih="tidak sesuai";
        }
        return pilih;
    }
    String PosisiLampu(){
        String pilih;
        if(test.getPilih_posisilampu()==getPosisilampu()){
            pilih="sesuai";
        }else{
            pilih="tidak sesuai";
        }
        return pilih;
    }
    String JumlahKipasAngin(){
        String pilih;
        if(test.getJumlahkipasangin()>=2){
            pilih="sesuai";
        }else{
            pilih="tidak sesuai";
        }
        return pilih;
    }
    String PosisiKipasAngin(){
        String pilih;
        if(test.getPilih_posisikipas()==getPosisikipasangin()){
            pilih="sesuai";
        }else{
            pilih="tidak sesuai";
        }
        return pilih;
    }
    String JumlahAC(){
        String pilih;
        if(test.getJumlahAC()>=1){
            pilih="sesuai";
        }else{
            pilih="tidak sesuai";
        }
        return pilih;
    }
    String PosisiAC(){
        String pilih;
        if(test.getPilih_posisiac()== getPosisiAC()){
            pilih="sesuai";
        }else{
            pilih="tidak sesuai";
        }
        return pilih;
    }
    String JumlahCCTV(){
        String pilih;
        if(test.getJumlahCCTV()==2){
            pilih="sesuai";
        }else{
            pilih="tidak sesuai";
        }
        return pilih;
    }
    String PosisiCCTV(){
        String pilih;
        if(test.getPosisiCCTV()==1&&test.getPosisiCCTV()==3){
            pilih="sesuai";
        }else{
            pilih="tidak sesuai";
        }
        return pilih;
    }
    String SSID(){
        String pilih;
        if(test.getSSID()==1){
            pilih="sesuai";
        }else{
            pilih = "tidak sesuai";
        }
        return pilih;
    }
    String loginusername(){
        String pilih;
        if(test.getPilih_username() .equals(getUsername())){
            pilih ="sesuai";
        }else{
            pilih="tidak sesuai";
        }
        return pilih;
    }
    String loginpasword(){
        String pilih;
        if (test.getPilih_pasword().equals(getPasword())){
            pilih="sesuai";
        }else{
            pilih ="tidak sesuai";
            
        }
        return pilih;
    }  
}



Deklarasi_fasilitas
import java.util.Scanner;

public class Deklarasi_fasilitas { // untuk menampilkan kondisi dari identitas kelas
    Scanner scan = new Scanner(System.in);
    void deklarasi (){
        analisa_sarana(new Fasilitas("Tahap Jumlah, Kondisi, Posisi Sarana"));
    }

    public void analisa_sarana(Fasilitas kondisi) {
        kondisi.deklarasi1();
    }
}

Input_Lingkungan
import java.io.Serializable;


public class Input_lingkungan implements Serializable{ // sebagai Serialz dari saving objek dan inputan lingkungan
    private int pilih_atap;
    private int pilih_dinding;
    private int pilih_jendela;
    private int pilih_pintu;
    private int pilih_lantai;
    private int pilih_sirkulasi;
    private int pencayahan;
    private int kelembapan;
    private int suhu;

    public int getPilih_atap() {
        return pilih_atap;
    }

    public void setPilih_atap(int pilih_atap) {
        this.pilih_atap = pilih_atap;
    }

    public int getPilih_dinding() {
        return pilih_dinding;
    }

    public void setPilih_dinding(int pilih_dinding) {
        this.pilih_dinding = pilih_dinding;
    }

    public int getPilih_jendela() {
        return pilih_jendela;
    }

    public void setPilih_jendela(int pilih_jendela) {
        this.pilih_jendela = pilih_jendela;
    }

    public int getPilih_pintu() {
        return pilih_pintu;
    }

    public void setPilih_pintu(int pilih_pintu) {
        this.pilih_pintu = pilih_pintu;
    }

    public int getPilih_lantai() {
        return pilih_lantai;
    }

    public void setPilih_lantai(int pilih_lantai) {
        this.pilih_lantai = pilih_lantai;
    }

    public int getPilih_sirkulasi() {
        return pilih_sirkulasi;
    }

    public void setPilih_sirkulasi(int pilih_sirkulasi) {
        this.pilih_sirkulasi = pilih_sirkulasi;
    }

    public int getPencayahan() {
        return pencayahan;
    }

    public void setPencayahan(int pencayahan) {
        this.pencayahan = pencayahan;
    }

    public int getKelembapan() {
        return kelembapan;
    }

    public void setKelembapan(int kelembapan) {
        this.kelembapan = kelembapan;
    }

    public int getSuhu() {
        return suhu;
    }

    public void setSuhu(int suhu) {
        this.suhu = suhu;
    }
    
}
Lingkungan
import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.io.FileOutputStream;
import java.io.IOException;
import java.io.ObjectInputStream;
import java.io.ObjectOutputStream;
import java.util.logging.Level;
import java.util.logging.Logger;

public class Lingkungan extends Ruangkelas implements Deklarasi{ // anak dari Ruangkelas dan interface method

    Input_lingkungan test = new Input_lingkungan();
    public Lingkungan(String kondisi) {//konstraktor
        super(kondisi);
    }
    
    @Override
    void deklarasi1() {
        setKondisiLingkungan(1, 1, 1, 1, 1);
        System.out.println(getKondisi());
        System.out.println("A. Bagaimana keaadaan lantai");
        System.out.println("1. bersih ");
        System.out.println("2. tidak bersih");
        System.out.print("Jawab : ");
        test.setPilih_lantai(scan.nextInt());
        System.out.println("Kondisi lantai :"+string1());
        
        System.out.println("B. Bagaimana keaadaan dinding");
        System.out.println("1. bersih");
        System.out.println("2. tidak bersih");
        System.out.print("Jawab : ");
        test.setPilih_dinding(scan.nextInt());
        System.out.println("Kondisi dinding :"+string2());
                
        System.out.println("C. Bagaimana keaadaan atap");
        System.out.println("1. bersih");
        System.out.println("2. tidak bersih");
        System.out.print("Jawab : ");  
        test.setPilih_atap(scan.nextInt());
        System.out.println("Kondisi atap :"+string3());
        
        System.out.println("D. Bagaimana keaadaan pintu");
        System.out.println("1. bersih");
        System.out.println("2. tidak bersih");
        System.out.print("Jawab : ");
        test.setPilih_pintu(scan.nextInt());
        System.out.println("Kondisi pintu :"+string4());
        
        System.out.println("E. Bagaimana keaadaan jendela");
        System.out.println("1. bersih");
        System.out.println("2. tidak bersih");
        System.out.print("Jawab : ");
        test.setPilih_jendela(scan.nextInt());
        System.out.println("Kondisi jendela :"+string5());
        System.out.println("");
        try(FileOutputStream fs = new FileOutputStream("data.txt")){
                ObjectOutputStream ob = new ObjectOutputStream(fs);
                ob.writeObject(test);
                ob.close();
            }catch(IOException e){
                e.printStackTrace();
            }
        
            try (FileInputStream fs = new FileInputStream("data.txt")){
                ObjectInputStream ib = new ObjectInputStream(fs);
                Input_lingkungan il = (Input_lingkungan) ib.readObject();
                System.out.println("Lantai "+il.getPilih_lantai());
                System.out.println("Atap "+il.getPilih_atap());
                System.out.println("Dinding "+il.getPilih_dinding());
                System.out.println("Jendela "+il.getPilih_jendela());
                System.out.println("Pintu "+il.getPilih_pintu());
                ib.close();
            } catch (ClassNotFoundException ex) {
                Logger.getLogger(Lingkungan.class.getName()).log(Level.SEVERE, null, ex);
            }catch(IOException e){
                e.printStackTrace();
            }
    }
    void saving_objek(){
        
    }
    @Override
    public void deklarasi2() {
        System.out.println(getKondisi());
        setKondisiLingkungan(1);
        System.out.println("A. Bagaimana sirkulasi udara kelas");
        System.out.println("1. lancar");
        System.out.println("2. tidak lancar");
        System.out.print("Jawab : ");
        test.setPilih_sirkulasi(scan.nextInt());
        System.out.println("Sirkulasi udara : "+string6());
        
        System.out.println("B. Berapa nilai pencayahan kelas");
        System.out.print("jawab : ");
        test.setPencayahan(scan.nextInt());
        System.out.println("Pencayahan :"+pencayahan());
                
        System.out.println("C. Berapa nilai kelembapan kelas");
        System.out.print("jawab : ");
        test.setKelembapan(scan.nextInt());
        System.out.println("Kelembapan :"+kelembapan());
        
        System.out.println("D. Berapa nilai suhu ruangan");
        System.out.print("jawab : ");
        test.setSuhu(scan.nextInt());
        System.out.println("Suhu :"+suhu());
        System.out.println("");
        try(FileOutputStream fs = new FileOutputStream("data.txt")){
                ObjectOutputStream ob = new ObjectOutputStream(fs);
                ob.writeObject(test);
                ob.close();
            }catch(IOException e){
                e.printStackTrace();
            }
        
            try (FileInputStream fs = new FileInputStream("data.txt")){
                ObjectInputStream ib = new ObjectInputStream(fs);
                Input_lingkungan il = (Input_lingkungan) ib.readObject();
                System.out.println("Sirkulasi udara "+il.getPilih_sirkulasi());
                System.out.println("Pencayahan "+il.getPencayahan());
                System.out.println("Kelembapan "+il.getKelembapan());
                System.out.println("Suhu "+il.getSuhu());
                ib.close();
            } catch (ClassNotFoundException ex) {
                Logger.getLogger(Lingkungan.class.getName()).log(Level.SEVERE, null, ex);
            }catch(IOException e){
                e.printStackTrace();
            }
        
    }
    
    
    
    @Override
    String string1() {   //kebersihan lantai   
        a=test.getPilih_lantai();
        b=getLantai();
        return super.string1();
    }

    @Override
    String string2() {//kebersihan dinding
        a=test.getPilih_dinding();
        b=getDinding();
        return super.string2();
    }
    
    @Override
    String string3() {//kebersihan atap
        a=test.getPilih_atap();
        b=getAtap();
        return super.string3();
    }

    @Override
    String string4() {// kebersihan pintu
        a=test.getPilih_pintu();
        b=getPintu();
        return super.string4();
    }

    @Override
    String string5() {//kebersihan jendela
        a=test.getPilih_jendela();
        b=getJendela();
        return super.string5();
    }

    @Override
    String string6() {//sirkulasi udara
        a=test.getPilih_sirkulasi();
        b=getSirkulasi_udara();
        return super.string6();
    }
    
    String pencayahan(){
        String pilih;
        if(test.getPencayahan()>=250 && test.getPencayahan()<=350){
            pilih = "sesuai";
        }else{
            pilih = "tidak sesuai";
        }
        return pilih;
    }
    String kelembapan(){
        String pilih;
        if(test.getKelembapan()>=70 && test.getKelembapan()<=80){
            pilih="sesuai";
        }else{
            pilih="tidak sesuai";
        }
        return pilih;
    }
    String suhu(){
        String pilih;
        if(test.getSuhu()>=25 && test.getSuhu()<=35){
            pilih = "sesuai";
        }else{
            pilih="tidak sesuai";
        }
        return pilih;
    }
}

Deklarasi_lingkungan
import java.util.Scanner;


public class Deklarasi_lingkungan {  // untuk menampilkan kondisi dari identitas kelas
    Scanner scan = new Scanner(System.in);
    void deklarasi (){
        deklarasi_lingkungan (new Lingkungan("Tahap Kondisi Lingkungan"));
        deklarasi_kebersihan (new Lingkungan("Tahap Kondisi Kebersihan"));
    }    

    public void deklarasi_lingkungan(Lingkungan test) {
        test.deklarasi1();
    }
    void deklarasi_kebersihan(Lingkungan test) {        
        test.deklarasi2();
    }
}

Input_kenyamanan
import java.io.Serializable;


public class Input_Kenyamanan implements Serializable{ // sebagai Serialz dari saving objek dan inputan kenyamanan

    private int pilih_kebisingan;
    private int pilih_bau;
    private int pilih_kebocoran;
    private int pilih_kerusakan;
    private int pilih_keausan;
    private int pilih_kekokohan;
    private int pilih_kuncipintu;
    private int pilih_kuncijendela;
    private int pilih_bahaya;

    public int getPilih_kebisingan() {
        return pilih_kebisingan;
    }

    public void setPilih_kebisingan(int pilih_kebisingan) {
        this.pilih_kebisingan = pilih_kebisingan;
    }

    public int getPilih_bau() {
        return pilih_bau;
    }

    public void setPilih_bau(int pilih_bau) {
        this.pilih_bau = pilih_bau;
    }

    public int getPilih_kebocoran() {
        return pilih_kebocoran;
    }

    public void setPilih_kebocoran(int pilih_kebocoran) {
        this.pilih_kebocoran = pilih_kebocoran;
    }

    public int getPilih_kerusakan() {
        return pilih_kerusakan;
    }

    public void setPilih_kerusakan(int pilih_kerusakan) {
        this.pilih_kerusakan = pilih_kerusakan;
    }

    public int getPilih_keausan() {
        return pilih_keausan;
    }

    public void setPilih_keausan(int pilih_keausan) {
        this.pilih_keausan = pilih_keausan;
    }

    public int getPilih_kekokohan() {
        return pilih_kekokohan;
    }

    public void setPilih_kekokohan(int pilih_kekokohan) {
        this.pilih_kekokohan = pilih_kekokohan;
    }

    public int getPilih_kuncipintu() {
        return pilih_kuncipintu;
    }

    public void setPilih_kuncipintu(int pilih_kuncipintu) {
        this.pilih_kuncipintu = pilih_kuncipintu;
    }

    public int getPilih_kuncijendela() {
        return pilih_kuncijendela;
    }

    public void setPilih_kuncijendela(int pilih_kuncijendela) {
        this.pilih_kuncijendela = pilih_kuncijendela;
    }

    public int getPilih_bahaya() {
        return pilih_bahaya;
    }

    public void setPilih_bahaya(int pilih_bahaya) {
        this.pilih_bahaya = pilih_bahaya;
    }
}
Kenyamanan
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import java.io.ObjectInputStream;
import java.io.ObjectOutputStream;
import java.util.logging.Level;
import java.util.logging.Logger;

public class Kenyamanan extends Ruangkelas implements Deklarasi{ // anak dari Ruangkelas dan interface method
    Input_Kenyamanan test = new Input_Kenyamanan();
    public Kenyamanan(String kondisi) {
        super(kondisi);//konstraktor
    }

    @Override
    void deklarasi1() {
        setKondisiKenyamanan(2, 2, 2, 2, 2);
        System.out.println(getKondisi());
        System.out.println("A. Apakah di kelas bising");
        System.out.println("1. Bising");
        System.out.println("2. Tidak Bising");
        System.out.print("Jawab : ");
        test.setPilih_kebisingan(scan.nextInt());
        System.out.println("Kebisingan :"+string1());
        
        System.out.println("B. Apakah di kelas bau");
        System.out.println("1. Bau");
        System.out.println("2. Tidak Bau");
        System.out.print("Jawab : ");
        test.setPilih_bau(scan.nextInt());
        System.out.println("Bau :"+string2());
               
        System.out.println("C. Apakah di kelas ada yang bocor");
        System.out.println("1. Ada ");
        System.out.println("2. Tidak Ada");
        System.out.print("Jawab : ");
        test.setPilih_kebocoran(scan.nextInt());
        System.out.println("Kebocoran :"+string3());
        
        System.out.println("D. Apakah di kelas ada aus");
        System.out.println("1. Ada ");
        System.out.println("2. Tidak Ada");
        System.out.print("Jawab : ");
        test.setPilih_keausan(scan.nextInt());
        System.out.println("Keausan :"+string4());
        
        System.out.println("E. Apakah di kelas ada yang rusak");
        System.out.println("1. Ada ");
        System.out.println("2. Tidak Ada ");
        System.out.print("Jawab : ");
        test.setPilih_kerusakan(scan.nextInt());
        System.out.println("Kerusakan :"+string5());
        System.out.println("");
        try(FileOutputStream fs = new FileOutputStream("data.txt")){
                ObjectOutputStream ob = new ObjectOutputStream(fs);
                ob.writeObject(test);
                ob.close();
            }catch(IOException e){
                e.printStackTrace();
            }
        
            try (FileInputStream fs = new FileInputStream("data.txt")){
                ObjectInputStream ib = new ObjectInputStream(fs);
                Input_Kenyamanan it = (Input_Kenyamanan) ib.readObject();
                System.out.println("Kebisingan "+it.getPilih_kebisingan());
                System.out.println("Bau "+it.getPilih_bau());
                System.out.println("Kebocoran "+it.getPilih_kebocoran());
                System.out.println("Kerusakan "+it.getPilih_kerusakan());
                System.out.println("Keausan "+it.getPilih_keausan());
                ib.close();
            } catch (ClassNotFoundException ex) {
                Logger.getLogger(Kenyamanan.class.getName()).log(Level.SEVERE, null, ex);
            }catch(IOException e){
                e.printStackTrace();
            }
    }

    @Override
    public void deklarasi2() {
        setKondisiKenyamanan(1, 1, 1, 1);
        System.out.println(getKondisi());
        System.out.println("A. Apakah kelas masih kokoh");
        System.out.println("1. Masih Kokoh");
        System.out.println("2. Tidak Kokoh");
        System.out.print("Jawab : ");
        test.setPilih_kekokohan(scan.nextInt());
        System.out.println("Kekokohan :"+string6());
        
        System.out.println("B. Bagaimana keaadaan kunci pintu");
        System.out.println("1. Ada");
        System.out.println("2. Tidak ada");
        System.out.print("Jawab : ");
        test.setPilih_kuncipintu(scan.nextInt());
        
        System.out.println("C. Bagaimana keaadaan kunci jendela");
        System.out.println("1. Ada");
        System.out.println("2. Tidak ada");
        System.out.print("Jawab : ");
        test.setPilih_kuncijendela(scan.nextInt());
        System.out.println("Analisis kunci pintu dan jendela :"+kunci());
        
        System.out.println("D. Apakah di kelas ada Bahaya");
        System.out.println("1. Aman");
        System.out.println("2. Tidak Aman");
        System.out.print("Jawab : ");
        test.setPilih_bahaya(scan.nextInt());
        System.out.println("Keamanan :"+string7());
        System.out.println("");
        try(FileOutputStream fs = new FileOutputStream("data.txt")){
                ObjectOutputStream ob = new ObjectOutputStream(fs);
                ob.writeObject(test);
                ob.close();
            }catch(IOException e){
                e.printStackTrace();
            }
        
            try (FileInputStream fs = new FileInputStream("data.txt")){
                ObjectInputStream ib = new ObjectInputStream(fs);
                Input_Kenyamanan it = (Input_Kenyamanan) ib.readObject();
                System.out.println("Kekokohan "+it.getPilih_kekokohan());
                System.out.println("Kunci pintu "+it.getPilih_kuncipintu());
                System.out.println("Kunci jendela "+it.getPilih_kuncijendela());
                System.out.println("Bahaya "+it.getPilih_bahaya());
                ib.close();
            } catch (ClassNotFoundException ex) {
                Logger.getLogger(Kenyamanan.class.getName()).log(Level.SEVERE, null, ex);
            }catch(IOException e){
                e.printStackTrace();
            }
    }

    @Override
    String string1() {
        a=test.getPilih_kebisingan();
        b=getKebisingan();
        return super.string1();
    }

    @Override
    String string2() {
        a=test.getPilih_bau();
        b=getBau();
        return super.string2();
    }

    @Override
    String string3() {
        a=test.getPilih_kebocoran();
        b=getKebocoran();
        return super.string3();
    }

    @Override
    String string4() {
        a=test.getPilih_keausan();
        b=getKeausan();
        return super.string4();
    }

    @Override
    String string5() {
        a=test.getPilih_kerusakan();
        b=getKerusakan();
        return super.string5();
    }

    @Override
    String string6() {
        a=test.getPilih_kekokohan();
        b=getKekokohan();
        return super.string6();
    }

    @Override
    String string7() {
        a=test.getPilih_bahaya();
        b=getBahaya();
        return super.string7();
    }
    String kunci(){
        String pilih;
        if(test.getPilih_kuncipintu()==getKunci_pintu() &&test.getPilih_kuncijendela()==getKunci_jendela()){
            pilih="sesuai";
        } else{
            pilih="tidak sesuai";
        }
        return pilih;
    }
}

Deklarasi_kenyamanan
import java.util.Scanner;

public class Deklarasi_Kenyamanan { // untuk menampilkan kondisi dari kenyamanan
    Scanner scan = new Scanner(System.in);
    void deklarasi(){
        deklarasi_kenyamanan(new Kenyamanan("Tahap Kondisi Kenyamanan"));
        deklarasi_keamanan(new Kenyamanan("Tahap Kondisi Keamanan"));      
    }
    public void deklarasi_kenyamanan(Kenyamanan test) {
        test.deklarasi1();
    }
    public void deklarasi_keamanan(Kenyamanan test) {
        test.deklarasi2();
    }
}

Deklarasi
public interface Deklarasi {
    void deklarasi2 ();
}

Tampil
public class Tampil { //untuk menampilkan method dari semua class yang ada untuk dipanggil
    public static void main(String[] args) {
        Deklarasi_lingkungan test1 = new Deklarasi_lingkungan();
        Deklarasi_Kenyamanan test2 = new Deklarasi_Kenyamanan();
        Deklarasi_kondisi test3 = new Deklarasi_kondisi(); 
        Deklarasi_fasilitas test4 = new Deklarasi_fasilitas();
        test3.deklarasi();
        test4.deklarasi();
        test1.deklarasi();  
        test2.deklarasi();
    }
}

