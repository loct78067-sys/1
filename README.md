pip install pure-python-adb
from ppadb.client import Client as AdbClient

client = AdbClient(host="127.0.0.1", port=5037)
device = client.device("192.168.1.3")
device.shell("input keyevent 3")


device.shell("input tap 500 1200")

device.shell("input swipe 300 1000 300 200 300")


device.shell('input text "Hello_Android"')
