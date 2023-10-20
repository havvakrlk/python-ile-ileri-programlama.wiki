salon1 = [['0', 'John Doe', '0', '0', 'Jane Smith'],
          ['0', 'Alice Johnson', '0', '0', '0'],
          ['0', '0', '0', 'Bob Brown', '0'],
          ['0', '0', '0', '0', '0'],
          ['0', '0', '0', '0', 'Ella Davis']]

salon2 = [['0', 'Charlie Wilson', '0', '0', '0'],
          ['0', '0', '0', '0', '0'],
          ['0', '0', 'Grace Martin', '0', '0'],
          ['0', '0', '0', '0', '0'],
          ['0', 'Samuel White', '0', '0', '0']]

while True:
    print("1. Koltuk Görüntüle")
    print("2. Bilet Al")
    print("3. Bilet İade")
    print("4. Bilet Kontrol")
    print("5. Çıkış")
    
    secim = input("Yapmak istediğiniz işlemi seçin (1/2/3/4/5): ")
    
    if secim == "1":
        salon = input("Hangi salonu görüntülemek istersiniz? (1/2): ")
        if salon == "1":
            for i in range(5):
                for j in range(5):
                    print(salon1[i][j], end=' ')
                print()
        elif salon == "2":
            for i in range(5):
                for j in range(5):
                    print(salon2[i][j], end=' ')
                print()
        else:
            print("Geçersiz salon numarası.")
    
    elif secim == "2":
        salon = input("Hangi salonda bilet almak istersiniz? (1/2): ")
        if salon == "1" or salon == "2":
            sira = int(input("Sıra numarasını girin (0-4): ")
            koltuk = int(input("Koltuk numarasını girin (0-4): ")
            
            if (salon == "1" and salon1[sira][koltuk] == "0") or (salon == "2" and salon2[sira][koltuk] == "0"):
                ad_soyad = input("Adınız ve soyadınızı girin: ")
                
                if salon == "1":
                    salon1[sira][koltuk] = ad_soyad
                else:
                    salon2[sira][koltuk] = ad_soyad
                
                print("Bilet satın alındı.")
            else:
                print("Bu koltuk dolu.")
        else:
            print("Geçersiz salon numarası.")
    
    elif secim == "3":
        salon = input("Hangi salondaki bileti iade etmek istersiniz? (1/2): ")
        if salon == "1" or salon == "2":
            sira = int(input("Sıra numarasını girin (0-4): ")
            koltuk = int(input("Koltuk numarasını girin (0-4): ")
            
            if salon == "1":
                salon1[sira][koltuk] = "0"
            else:
                salon2[sira][koltuk] = "0"
            
            print("Bilet iade edildi.")
        else:
            print("Geçersiz salon numarası.")
    
    elif secim == "4":
        ad_soyad = input("Bilet kontrolü için adınızı girin: ")
        bulundu = False
        for i in range(5):
            for j in range(5):
                if salon1[i][j] == ad_soyad:
                    print(f"{ad_soyad} adına ait bilet bulundu. Salon 1, Sıra: {i}, Koltuk: {j}")
                    bulundu = True
                    break
                elif salon2[i][j] == ad_soyad:
                    print(f"{ad_soyad} adına ait bilet bulundu. Salon 2, Sıra: {i}, Koltuk: {j}")
                    bulundu = True
                    break
        if not bulundu:
            print(f"{ad_soyad} adına ait bilet bulunamadı.")
    
    elif secim == "5":
        print("Programdan çıkılıyor.")
        break
    
    else:
        print("Geçersiz seçim. Lütfen tekrar deneyin.")