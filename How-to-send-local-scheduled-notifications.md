
## Task : To Implement daily notifications

### Steps 
1. We need permission to display notifications and we can achieve this by using `expo-permissions` package and here is  the code to check the status of the permission

```js
import * as Permissions from "expo-permissions";

const res = await Permissions.askAsync(Permissions.NOTIFICATIONS);

const {status} = res // status == 'granted' 

```
2. To send a notification we need to create something called `channel` and need to pass a object to the channel and here is the sample how it looks like
```js
import {Notification} from 'react-native'

// object to pass for a notification channel
const channel = {
    name: "Daily Reminder",
    description: "A daily remainder to keep you tracked",
    sound: true,
    priority: "high",
}

 Notifications.createChannelAndroidAsync(
 	NOTIFICATION_CHANNEL_ID, // any random constant
	channel
)
```
3. Now to implement the daily notifications here are the steps i followed:
	1. We'll create a scheduled notifications and store the result in local storage
	2. To know when to send notification we can set a property to `true` if we scheduled it 

This is the final code

```js
import { AsyncStorage } from "react-native";
import { Notifications } from "expo";

import * as Permissions from "expo-permissions";
import { primary } from "./colors";

const STORAGE_KEY = "NOTIFICATION";
const NOTIFICATION_CHANNEL_ID = "QUICK_REMAINDERS";

export function removeNotifications() {
  return AsyncStorage.removeItem(STORAGE_KEY).then(
    Notifications.cancelAllScheduledNotificationsAsync
  );
}

function sendNotification() {
  return {
    title: "Flashcards",
    body: "👋 Forgot to study? here's a quick remainder",
    ios: {
      sound: true,
    },
    android: {
      channelId: NOTIFICATION_CHANNEL_ID,
      sticky: false,
      color: primary,
    },
  };
}

function createNotificationChannel() {
  return {
    name: "Daily Reminder",
    description: "A daily remainder to keep you tracked",
    sound: true,
    priority: "high",
  };
}

export function createLocalNotification() {
  AsyncStorage.getItem(STORAGE_KEY)
    .then(JSON.parse)
    .then((data) => {
      if (data === null) {
        Permissions.askAsync(Permissions.NOTIFICATIONS).then(({ status }) => {
          if (status === "granted") {
            Notifications.createChannelAndroidAsync(
              NOTIFICATION_CHANNEL_ID,
              createNotificationChannel()
            )
              .then(() => {
                Notifications.cancelAllScheduledNotificationsAsync();

                const nextDay = new Date();

                nextDay.setDate(nextDay.getDate() + 1);
                nextDay.setHours(20);
                nextDay.setMinutes(0);

                Notifications.scheduleLocalNotificationAsync(
                  sendNotification(),
                  {
                    time: nextDay,
                    repeat: "day",
                  }
                );

                AsyncStorage.setItem(STORAGE_KEY, JSON.stringify(true));
              })
              .catch((error) => {
                console.log("error", error);
              });
          }
        });
      }
    });
}
```