# Private-os
a simulator Dos os by python
import time

timer = 13

print("IBM 111")
print("Press B to enter BIOS")

while timer > 0:
    print("Booting in", timer, "seconds...")
    
    choice = input("Press B or ENTER: ").lower()

    if choice == "b":
        print("Entering BIOS...")
        print("====================")
        print("PRIVATE OS BIOS v0.1")
        print("====================")
        print("1. System Information")
        print("2. Boot Settings")
        print("3. Exit BIOS")
        
        bios = input("BIOS> ")

    if bios == "1":
       print("==============================")
       print("      SYSTEM INFORMATION")
       print("==============================")
       print("CPU: Intel Core i7, 13th Gen")
       print("Storage: 256 GB")
       print("RAM: 720 KB")
       print("Operating System: PRIVATE OS")
       print("Architecture: DOS")
       print("Graphics: Text Mode")

    elif bios == "2":
      print("==============================")
      print("        BOOT SETTINGS")
      print("==============================")
      print("Boot Device: SSD")
      print("Dual System: YES")
      print("Maximum OS entries: 3 (Simulation)")

    elif bios == "3":
      print("Exiting BIOS...")
      break
    timer -= 1

print("Starting PRIVATE OS...")
print("\n" * 50)
print("================================")
print("          PRIVATE OS v0.1")
print("================================")
print("MS DOS Kernel Simulator")

cash=0
apps=0
stock=[]
storange=256
sapp=["whatsapp","telegram","netflix","tiktock","VSCODE","minecraft","roblox","call of duty"]

while True:
    command = input("MS-DOS> ").lower()

    if command == "help":
        print("Commands:")
        print("  help")
        print("  about")
        print("  clear")
        print("  files")
        print("  appstore")
        print("  install")
        print("  shutdown")

    elif command == "about":
        print("PRIVATE OS operating system based on MS-DOS")

    elif command == "clear":
        print("\n" * 50)

    elif command == "files":
        print("COMING SOON")

    elif command == "appstore":
        print("===============================")
        print("APPS:")
        print("WhatsApp, Telegram, Netflix")
        print("TikTok, VS Code")
        print("===============================")
        print("GAMES:")
        print("Minecraft - 45 dollars")
        print("Roblox")
        print("Call of Duty - 100 dollars")

    elif command == "install":
        app = input("Enter app: ").lower()

        if app in sapp:
            if app not in stock:
                storange -= 5
                stock.append(app)
                apps += 1
                print("Installed successfully!")
            else:
                print("App already installed!")
        else:
            print("App not found!")

    elif command == "shutdown":
        print("Shutting down PRIVATE OS...")
        break

    else:
        print("Unknown command:", command)
