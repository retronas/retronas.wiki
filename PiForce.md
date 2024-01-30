# PiForce
Netboot naomi, chihiro and triforce based hardware

### Caveats
- Only supports python2
- requires additional hardware to start
- code is broken on python3, needs to be forked/fixed

Used as a basis to theorize docker integration in the [docker-example](https://github.com/retronas/retronas/tree/docker-example) branch (note may be deleted). The docker implementation takes around 15m to build on RPI4

Cannot be tested fully, no-one on the team has the hardware.

### References
* https://github.com/travistyoj/piforcetools


### python 2to3 review

```
--- triforcetools.py	(original)
+++ triforcetools.py	(refactored)
@@ -34,7 +34,7 @@
 	s.send(struct.pack("<II", 0xf0000004, addr))
 	data = readsocket(0x20)
 	res = ""
-	for d in xrange(0x10):
+	for d in range(0x10):
 		res += data[4 + (d ^ 3)]
 	return res
 
@@ -99,7 +99,7 @@
 	s.send(struct.pack("<II", 0x17000004, data))
 
 def DIMM_DumpToFile(file):
-	for x in xrange(0, 0x20000, 1):
+	for x in range(0, 0x20000, 1):
 		file.write(DIMM_Read(x * 0x8000, 0x8000))
 		sys.stderr.write("%08x\r" % x)
 
```

```
--- piforcetools.py	(original)
+++ piforcetools.py	(refactored)
@@ -44,7 +44,7 @@
 
 # Purge game dictionary of game files that can't be found
 missing_games = []
-for key, value in games.iteritems():
+for key, value in games.items():
     if not os.path.isfile(rom_dir+value):
         missing_games.append(key)
 for missing_game in missing_games:
@@ -57,13 +57,13 @@
     lcd.message("NO GAMES FOUND!")
     sleep(1)
     iterator  = iter(commands)
-    selection = iterator.next()
+    selection = next(iterator)
     mode = "commands"
     lcd.clear()
     lcd.message(selection)
 else:
-    iterator  = iter(collections.OrderedDict(sorted(games.items(), key=lambda t: t[0])))
-    selection = iterator.next()
+    iterator  = iter(collections.OrderedDict(sorted(list(games.items()), key=lambda t: t[0])))
+    selection = next(iterator)
     mode = "games"
     lcd.message(selection)
 
@@ -130,8 +130,8 @@
         if lcd.LEFT not in pressedButtons and len(games) > 0:
             pressedButtons.append(lcd.LEFT)
             mode      = "games"
-            iterator  = iter(collections.OrderedDict(sorted(games.items(), key=lambda t: t[0])))
-            selection = iterator.next()
+            iterator  = iter(collections.OrderedDict(sorted(list(games.items()), key=lambda t: t[0])))
+            selection = next(iterator)
             previous  = None
             lcd.clear()
             lcd.message("Games")
@@ -147,7 +147,7 @@
             pressedButtons.append(lcd.RIGHT)
             mode      = "commands"
             iterator  = iter(commands)
-            selection = iterator.next()
+            selection = next(iterator)
             previous  = None
             lcd.clear()
             lcd.message("Commands")
@@ -162,16 +162,16 @@
         if lcd.UP not in pressedButtons and previous != None:
             pressedButtons.append(lcd.UP)
             if mode is "games":
-                iterator = iter(collections.OrderedDict(sorted(games.items(), key=lambda t: t[0])))
+                iterator = iter(collections.OrderedDict(sorted(list(games.items()), key=lambda t: t[0])))
             else:
                 iterator = iter(commands)
-            needle = iterator.next()
+            needle = next(iterator)
             selection = previous
             previous = needle
             while selection != needle and selection != previous:
                 previous = needle
                 try:
-                    needle = iterator.next()
+                    needle = next(iterator)
                 except StopIteration:
                     break
             lcd.clear()
@@ -185,13 +185,13 @@
             pressedButtons.append(lcd.DOWN)            
             previous = selection
             try:
-                selection = iterator.next()
+                selection = next(iterator)
             except StopIteration:
                 if mode is "games":
-                    iterator = iter(collections.OrderedDict(sorted(games.items(), key=lambda t: t[0])))
+                    iterator = iter(collections.OrderedDict(sorted(list(games.items()), key=lambda t: t[0])))
                 else:
                     iterator = iter(commands)
-                selection = iterator.next()
+                selection = next(iterator)
             lcd.clear()
             lcd.message(selection)
     elif lcd.DOWN in pressedButtons:
```

```
--- Adafruit_I2C.py	(original)
+++ Adafruit_I2C.py	(refactored)
@@ -47,7 +47,7 @@
     return val
 
   def errMsg(self):
-    print "Error accessing 0x%02X: Check your I2C address" % self.address
+    print("Error accessing 0x%02X: Check your I2C address" % self.address)
     return -1
 
   def write8(self, reg, value):
@@ -55,8 +55,8 @@
     try:
       self.bus.write_byte_data(self.address, reg, value)
       if self.debug:
-        print "I2C: Wrote 0x%02X to register 0x%02X" % (value, reg)
-    except IOError, err:
+        print("I2C: Wrote 0x%02X to register 0x%02X" % (value, reg))
+    except IOError as err:
       return self.errMsg()
 
   def write16(self, reg, value):
@@ -64,19 +64,19 @@
     try:
       self.bus.write_word_data(self.address, reg, value)
       if self.debug:
-        print ("I2C: Wrote 0x%02X to register pair 0x%02X,0x%02X" %
-         (value, reg, reg+1))
-    except IOError, err:
+        print(("I2C: Wrote 0x%02X to register pair 0x%02X,0x%02X" %
+         (value, reg, reg+1)))
+    except IOError as err:
       return self.errMsg()
 
   def writeList(self, reg, list):
     "Writes an array of bytes using I2C format"
     try:
       if self.debug:
-        print "I2C: Writing list to register 0x%02X:" % reg
-        print list
+        print("I2C: Writing list to register 0x%02X:" % reg)
+        print(list)
       self.bus.write_i2c_block_data(self.address, reg, list)
-    except IOError, err:
+    except IOError as err:
       return self.errMsg()
 
   def readList(self, reg, length):
@@ -84,11 +84,11 @@
     try:
       results = self.bus.read_i2c_block_data(self.address, reg, length)
       if self.debug:
-        print ("I2C: Device 0x%02X returned the following from reg 0x%02X" %
-         (self.address, reg))
-        print results
+        print(("I2C: Device 0x%02X returned the following from reg 0x%02X" %
+         (self.address, reg)))
+        print(results)
       return results
-    except IOError, err:
+    except IOError as err:
       return self.errMsg()
 
   def readU8(self, reg):
@@ -96,10 +96,10 @@
     try:
       result = self.bus.read_byte_data(self.address, reg)
       if self.debug:
-        print ("I2C: Device 0x%02X returned 0x%02X from reg 0x%02X" %
-         (self.address, result & 0xFF, reg))
+        print(("I2C: Device 0x%02X returned 0x%02X from reg 0x%02X" %
+         (self.address, result & 0xFF, reg)))
       return result
-    except IOError, err:
+    except IOError as err:
       return self.errMsg()
 
   def readS8(self, reg):
@@ -108,10 +108,10 @@
       result = self.bus.read_byte_data(self.address, reg)
       if result > 127: result -= 256
       if self.debug:
-        print ("I2C: Device 0x%02X returned 0x%02X from reg 0x%02X" %
-         (self.address, result & 0xFF, reg))
+        print(("I2C: Device 0x%02X returned 0x%02X from reg 0x%02X" %
+         (self.address, result & 0xFF, reg)))
       return result
-    except IOError, err:
+    except IOError as err:
       return self.errMsg()
 
   def readU16(self, reg):
@@ -119,9 +119,9 @@
     try:
       result = self.bus.read_word_data(self.address,reg)
       if (self.debug):
-        print "I2C: Device 0x%02X returned 0x%04X from reg 0x%02X" % (self.address, result & 0xFFFF, reg)
+        print("I2C: Device 0x%02X returned 0x%04X from reg 0x%02X" % (self.address, result & 0xFFFF, reg))
       return result
-    except IOError, err:
+    except IOError as err:
       return self.errMsg()
 
   def readS16(self, reg):
@@ -129,14 +129,14 @@
     try:
       result = self.bus.read_word_data(self.address,reg)
       if (self.debug):
-        print "I2C: Device 0x%02X returned 0x%04X from reg 0x%02X" % (self.address, result & 0xFFFF, reg)
+        print("I2C: Device 0x%02X returned 0x%04X from reg 0x%02X" % (self.address, result & 0xFFFF, reg))
       return result
-    except IOError, err:
+    except IOError as err:
       return self.errMsg()
 
 if __name__ == '__main__':
   try:
     bus = Adafruit_I2C(address=0)
-    print "Default I2C bus is accessible"
+    print("Default I2C bus is accessible")
   except:
-    print "Error accessing default I2C bus"
+    print("Error accessing default I2C bus")
```

```
--- Adafruit_CharLCDPlate.py	(original)
+++ Adafruit_CharLCDPlate.py	(refactored)
@@ -449,9 +449,9 @@
            ('Teal', lcd.TEAL), ('Blue'  , lcd.BLUE)  , ('Violet', lcd.VIOLET),
            ('Off' , lcd.OFF) , ('On'    , lcd.ON))
 
-    print "Cycle thru backlight colors"
+    print("Cycle thru backlight colors")
     for c in col:
-       print c[0]
+       print(c[0])
        lcd.clear()
        lcd.message(c[0])
        lcd.backlight(c[1])
@@ -463,7 +463,7 @@
            (lcd.DOWN  , 'Down'  , lcd.GREEN),
            (lcd.RIGHT , 'Right' , lcd.VIOLET))
     
-    print "Try buttons on plate"
+    print("Try buttons on plate")
     lcd.clear()
     lcd.message("Try buttons")
     prev = -1
@@ -471,7 +471,7 @@
         for b in btn:
             if lcd.buttonPressed(b[0]):
                 if b is not prev:
-                    print b[1]
+                    print(b[1])
                     lcd.clear()
                     lcd.message(b[1])
                     lcd.backlight(b[2])
```





