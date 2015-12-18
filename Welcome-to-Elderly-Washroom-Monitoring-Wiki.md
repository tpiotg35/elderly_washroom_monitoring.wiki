## **Welcome to Elderly Washroom Monitoring Wiki!**

### _Problems_

In Singapore, the number of old people aged 65 and above who lives alone has nearly tripled over the last 15 years to 42,100 last year, up from 14,500 in year 2000. The number of elderly people living alone is likely to increase to 83,000 by year 2030. This number does not include seniors who are left alone at home when their children head out for work in the day.

It is common for doctors to instruct the patient to record the frequency of going to the washroom after surgery or on certain medication in order to detect any complications. Most elderly will not be able to remember the frequency of washroom visits or they might not even bother to keep track of it.  If the family members or caregivers ask them, they might also get annoyed and just provide inaccurate information.

About 70% of the accidents at home happened in the washroom especially to the elderly. 

### _Challenges_

Security camera is commonly being thought of when considering to monitor the activities at home.  However, most elderly see these remote monitoring devices as an intrusion of their privacy as they feel that they are being under constant surveillance.  Family members and caregivers cannot afford to monitor the elderly frequently.   It is a challenge to assure seniors’ safety without compromising their privacy or unnecessarily changing their lifestyle, but also able to alert the family members and caregivers when any abnormality is being detected. 

The devices used must be cost efficient and affordable.

### _Device Setup_

Let's take a look at the Raspberry Pi and sensors setup.

![20151217_163226](https://cloud.githubusercontent.com/assets/16329710/11865297/18efb3c0-a4de-11e5-8557-30ce0dca2fc3.jpg)
_PIR Motion Sensor for sensing elderly going in and out of the washroom. (As shown above)_

![20151217_163017](https://cloud.githubusercontent.com/assets/16329710/11865681/8f91720a-a4e0-11e5-95a4-c0c16d33ee74.jpg)
_LED Light blinks when the threshold is reached. (As shown above)_

![20151217_162738](https://cloud.githubusercontent.com/assets/16329710/11866786/3d237ce0-a4e8-11e5-92b4-159c447471b8.jpg)
_Buzzer sounds off when the threshold is reached. (As shown above)_

![20151217_162550](https://cloud.githubusercontent.com/assets/16329710/11866839/7821d60c-a4e8-11e5-8e1a-b41b602bd962.jpg)
_Setup of Raspberry Pi + Grove Pi with all the sensors connected. (As shown above)_

### _Service Definition_

A motion sensor is installed near the door / door frame of the washroom to monitor the movement of the elderly staying alone at home. If there is any abnormality such as, the elderly not coming out of the washroom after a long period of time, no movement detected at all after a period of time, or have visited the washroom too many times, an alert will be sent to the family members or caregivers. 

The LED light and buzzer can be installed outside the main gate to alert the neighbours when an emergency situation arises. 

This solution is also able to collect the number of times the elderly has gone to the washroom, the time he/she spent in the washroom and sent the real time data to cloud for data analysis. 

The information provided by the elderly themselves or anyone who helps to monitor the elderly will not be very accurate as elderly will tend to forget or could not be bothered to track the number of times and durations they go to the washroom. The person taking care of elderly will not be able to track him/her 24 hours as he/she still needs to at least go to sleep and going to washroom. The motion sensor will be able to collect data more accurately.

![kibana](https://cloud.githubusercontent.com/assets/16329710/11874075/c49953ea-a518-11e5-923a-8942f70d57cf.jpg)
_Kibana Dashboard showing data of the past 8 hours. (As shown above)_

The dashboard is available for the family members, caregivers and even healthcare professionals to allow them to track and monitor trends and patterns over time that may be indicative of health or other complications after surgery or medications of the elderly. 

Many elderly folk are resistant to other living arrangements. They have gotten used to living alone for so many years, they wouldn’t want any changes.  This application using a simple motion sensor mounting somewhere near the washroom. It does not require the elderly to wear any devices or pressing any button, no change in lifestyle is required.

The privacy of the elderly will not be invaded as no surveillance camera is required.

The cost of deploying the system is very affordable. The cost involved will be a one-time cost for the devices to be deployed which includes a Raspberry Pi with a PIR motion sensor and a monthly subscription fee for the web services. This solution will be very suitable for elderly who is independent and requires minimum supervision. The cost will be much lower compared to hiring a domestic helper or engaging someone to monitor the elderly just to monitor his/her washroom patterns. 

In terms of market value, as Singapore will have around 900,000 elderly aged 65 and above in 2030. The proposed solution will be a great help to the family members and caregivers if it is implemented successfully.

## _Python Script_
import time
import grovepi
import datetime
import ssl
import json
import paho.mqtt.client as mqtt

# TODO: Name of our Raspberry Pi, also known as our "Thing Name"
deviceName = "g27_pi"
# TODO: Public certificate of our Raspberry Pi, as provided by AWS IoT.
deviceCertificate = "09ad9c1d6a-certificate.pem.crt"
# TODO: Private key of our Raspberry Pi, as provided by AWS IoT.
devicePrivateKey = "09ad9c1d6a-private.pem.key"
# Root certificate to authenticate AWS IoT when we connect to their server.
awsCert = "aws-iot-rootCA.crt"
 
# Connect the Grove PIR Motion Sensor to digital port D3
pir_sensor = 3
led = 4
buzzer = 2
current_state = 0
daily_counter = 0
daily_previous = 0
now = datetime.datetime.now()
start = time.time()
end = time.time()
elapsed_time = 0
start_time = 0
isConnected = False

grovepi.pinMode(pir_sensor,"INPUT")
grovepi.pinMode(led,"OUTPUT")
grovepi.pinMode(buzzer,"OUTPUT")

# This is called when we are connected to AWS IoT via MQTT.
def on_connect(client2, userdata, flags, rc):
    print("Connected to AWS IoT...")
    # Subscribe to our MQTT topic so that we will receive notifications of updates.
    client2.subscribe("$aws/things/" + deviceName + "/shadow/update")
    global isConnected
    isConnected = True

# This is called when we receive a subscription notification from AWS IoT.
def on_message(client2, userdata, msg):
    print(msg.topic + " " + str(msg.payload))


# Print out log messages for tracing.
def on_log(client2, userdata, level, buf):
    print("Log: " + buf)

# Create an MQTT client for connecting to AWS IoT via MQTT.
client = mqtt.Client("awsiot")
client.on_connect = on_connect
client.on_message = on_message
client.on_log = on_log

# Set the certificates and private key for connecting to AWS IoT.  TLS 1.2 is mandatory for AWS IoT and is supported
# only in Python 3.4 and later, compiled with OpenSSL 1.0.1 and later.
client.tls_set(awsCert, deviceCertificate, devicePrivateKey, ssl.CERT_REQUIRED, ssl.PROTOCOL_TLSv1_2)

# Connect to AWS IoT server.  Use AWS command line "aws iot describe-endpoint" to get the address.
print("Connecting to AWS IoT...")
client.connect("A1P01IYM2DOZA0.iot.us-west-2.amazonaws.com", 8883, 60)

# Start a background thread to process the MQTT network commands concurrently, including auto-reconnection.
client.loop_start()

while True:
    try:
        # If we are not connected yet to AWS IoT, wait 1 second and try again.
        if not isConnected:
            time.sleep(1)
            continue

        grovepi.digitalWrite(led,0)
        grovepi.digitalWrite(buzzer,0)

        # Sense motion, usually human, within the target range
        if grovepi.digitalRead(pir_sensor):
            current_state=current_state+1
            if current_state == 1:
                start_time = time.time()
                elapsed_time = int(time.time() - start_time)
                print ('-')
                print ('Elderly has entered the washroom.')
                print ("Date: %s/%s/%s" % (now.day, now.month, now.year))
                print ("Time: %s:%s:%s" % (now.hour, now.month, now.second))
                # Read sensor values. Prepare our sensor data in JSON format.
                payload = json.dumps({
                    "state": {
                        "reported": {
                            "motion": current_state,
                            "timestamp": datetime.datetime.now().isoformat(),
                            "elapsed_time": elapsed_time,
                        }
                    }
                })
                print("Sending sensor data to AWS IoT: ", payload)

                # Publish our sensor data to AWS IoT via the MQTT topic, also known as updating our "Thing Shadow".
                client.publish("$aws/things/" + deviceName + "/shadow/update", payload)
                print("Sent to AWS IoT")

            elif current_state == 2:
                elapsed_time = int(time.time() - start_time)
                print ('-')
                print ('Elderly has exited the washroom.')
                print ("Date: %s/%s/%s" % (now.day, now.month, now.year))
                print ("Time: %s:%s:%s" % (now.hour, now.month, now.second))
                print ('Time taken: ', elapsed_time, 'seconds')
                daily_counter = daily_previous + 1
                print ('Number of washroom visits: ', daily_counter)
                daily_previous = daily_previous + 1
                payload = json.dumps({
                    "state": {
                        "reported": {
                            "motion": current_state,
                            "timestamp": datetime.datetime.now().isoformat(),
                            "elapsed_time": elapsed_time,
                        }
                    }
                })
                print("Sending sensor data to AWS IoT: ", payload)

                # Publish our sensor data to AWS IoT via the MQTT topic, also known as updating our "Thing Shadow".
                client.publish("$aws/things/" + deviceName + "/shadow/update", payload)
                print("Sent to AWS IoT")
                current_state = 0
                start_time = 0
                elapsed_time = 0
                grovepi.digitalWrite(led,0)
                grovepi.digitalWrite(buzzer,0)

            time.sleep(3)

        else:
            if current_state != 0:
                elapsed_time = int(time.time() - start_time)
                # Read sensor values. Prepare our sensor data in JSON format.
                payload = json.dumps({
                    "state": {
                        "reported": {
                            "motion": current_state,
                            "timestamp": datetime.datetime.now().isoformat(),
                            "elapsed_time": elapsed_time,
                        }
                    }
                })
                print("Sending sensor data to AWS IoT: ", payload)

                # Publish our sensor data to AWS IoT via the MQTT topic, also known as updating our "Thing Shadow".
                client.publish("$aws/things/" + deviceName + "/shadow/update", payload)
                print("Sent to AWS IoT")

            print ('-')
            print ('Current State: ', current_state)
            print ('Elapsed time: ', elapsed_time)
            time.sleep(1)
            #For demonstration purpose, the threshold for warning is set at 10 seconds.
            if elapsed_time > 10:
                grovepi.digitalWrite(led,1)
                grovepi.digitalWrite(buzzer,1)
                print ('Warning! Elderly is taking too long!')


        # if your hold time is less than this, you might not see as many detections
        time.sleep(.3)

        # Read sensor values. Prepare our sensor data in JSON format.
        #payload = json.dumps({
        #    "state": {
        #        "reported": {
        #            "motion": current_state,
        #            "timestamp": datetime.datetime.now().isoformat(),
        #            "elapsed_time": elapsed_time,
        #        }
        #    }
        #})
        #print("Sending sensor data to AWS IoT: ", payload)

 