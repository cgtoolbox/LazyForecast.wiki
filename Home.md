We often ask me, "What can we do with python ???". Well I usually reply "A lot a stuff", so I needed a proper example :)

I'm lazy, I never check weather forecast ! And I live in south of France so, is that really useful ? It's never rainy here anyway ... until ... it is ! And I'm riding my biclycle daily to go to work. Sooo anoying to see that you'll have to get back home under the rain :(

I have the solution ! => LazyForecast :)

It check the weather forecast the next 12 hours and check the precipitation accumulation. And send me a SMS directly to my phone to tell me to take my raincoat or not :) ( I'm not too lazy to check my SMS ! )

The script can be used with free or trial API and providers. It's based on:

Twilio, to send SMS ( free trial to one verified phone number )
Weatherbit, free to get weather forcast hourly for the next 48 hours
pythonanywhere, free up to one app and one daily task. This allows you to run the script daily, say, every morning, 5 minutes before you leave for work ? :)

![](https://github.com/cgtoolbox/LazyForecast/blob/master/lazy_forecast_sms.jpg)
