## Description
The sysmoUSIM-SJS1 is a programmable SIM card that complies with the ISO/IEC 7816 and 3GPP specifications. It can be used for various mobile network applications, such as 2G, 3G, and 4G networks. The card supports various security features, including authentication and encryption algorithms, which make it suitable for secure communication applications.

## Install Dependencies
```python
sudo apt-get update && sudo apt-get upgrade -y
sudo apt-get install -y pcsc-tools pcscd libccid swig python-dev python3-dev python-setuptools python3-setuptools python3-serial libpcsclite-dev git 
sudo apt install python3-pip   
pip install construct gsm0338 cmd2 jsonpath_ng 
pip3 install construct gsm0338 cmd2 jsonpath_ng bidict
sudo pip3 install pyscard pytlv    
sudo apt install python3-pyscard
```

## Install Pysim
PySim is an open-source SIM card programming tool that allows users to program and manage SIM cards using a computer. The tool supports various types of SIM cards, including programmable SIMs like the ones offered by Sysmocom, as well as regular SIMs and USIMs. With PySim, users can read, write, and update the contents of a SIM card, including the IMSI, Ki, and OPC codes. The tool also allows for backup and restoration of SIM card data, making it a useful tool for managing large numbers of SIM cards.
```python
git clone git://git.osmocom.org/pysim.git
```

## Setting
To check the status of the connection of the card, it is necessary to use 'pcsc_scan', which verifies the connection status between the computer and the card reader. It tells us the type of card that is being used.
```python
sudo pcsc_scan
```

When programming the cards, it is necessary to consider the following parameters: knowing the IMSI code, which is unique for each SIM card, the Ki and OPC, which are obtained when configuring the software. It is also necessary to have the ADM1_KEY, which is unique for each SIM card and is provided by the provider (in this case Sysmocom). On the other hand, the MCC (Mobile Country Code) and MNC (Mobile Network Code) codes are set by the user and indicate the country and mobile network operator. To program the cards, it is necessary to take into account the following lines of code.
```python
git checkout zecke/tmp2       # Enter programming mode.
git checkout master           # Enter read mode.
git branch                    # Verify which mode the software is currently in.
```

Taking the above into account, we proceed with the programming of the card, so the first step is to access the folder where we cloned the pysim repository and run the pySim-read.py file to verify if the SIM card is connected. Then, we run the pySim-prog.py program, specifying the parameters that we want to configure.
```python
cd pysim
sudo python3 ./pySim-read.py -p0 
sudo python3 ./pySim-prog.py -p0 -t sysmoUSIM-SJS1 -x 208 -y 95 -a 00811114 -i 208950000000001 -s 8988211000000110521 -o 8e27b6af0e692e750f32667a3b14605d -k 8baf473f2f8fd09487cccbd7097c6862   
```

To specify the parameters that you want to modify, you must enter -t indicating the type of card used, -x is the MCC, -y is the MNC, -a which is the ADM_KEY that the SIM card uses, -i is the IMSI, -s is the card ID identifier, -o is the OPC and finally -k which is the Ki. The Ki and OPC are provided by the OAI-HSS database.
