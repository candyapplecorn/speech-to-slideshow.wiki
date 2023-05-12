After doing a fair amount of research, it seems that there are several options for APIs for performing voice transcription. However they all charge money. Some have free tiers but those quickly turn into pay as you go models after only a few hours. As an example, google has a free tier that turns into a paid tier once you exceed 60 hours in one month. See: [google voice api](https://cloud.google.com/speech-to-text?utm_source=bing&utm_medium=cpc&utm_campaign=na-US-all-en-dr-skws-all-all-trial-e-dr-1605212&utm_content=text-ad-none-any-DEV_c-CRE_-ADGP_Desk%20%7C%20SKWS%20-%20EXA%20%7C%20Txt%20_%20AI%20%26%20ML%20_%20Speech-to-Text_Audio%2FText-KWID_43700063330357270-kwd-77515773794875%3Aloc-190&utm_term=KW_Audio%20Transcription-ST_Audio%20Transcription&gclid=f3197b19f66d180c56bc1f423b169408&gclsrc=3p.ds&msclkid=f3197b19f66d180c56bc1f423b169408)

You can run whisper AI locally but it is very slow. See: "_For example, I fed the audio from a 24-minute-long interview into Whisper, running on my M1 MacBook Pro; it took around 52 minutes to transcribe the whole file._" ([source](https://www.theverge.com/2022/9/23/23367296/openai-whisper-transcription-speech-recognition-open-source)).

Computer devices like Apple iPhones and computers and also android phones all have local speech transcription built-in. It's not perfect but it's free and it's fast and it runs locally on whatever device the user may have. So it may be more convenient to perform the transcription live on the device rather than passing around a recorded audio file as an input for some other program or process step.

Here's a dockerized web program called [web whisper](https://codeberg.org/pluja/web-whisper/wiki/Development-setup). Please see these instructions for running this program: [Web Whisper Docker Instructions](https://codeberg.org/pluja/web-whisper/wiki/Development-setup)

After hours of debugging, I am blocked because the program does not run on the Mac computer at the moment. See:

* https://github.com/ggerganov/whisper.cpp/pull/706/files
* https://github.com/ggerganov/whisper.cpp/issues/199#issuecomment-1331318680
* https://codeberg.org/pluja/web-whisper/issues/35#issuecomment-910267

In the meantime, I should focus on other things

EDIT: A day or so later, the maintainer of the pull request that was _supposed_ to fix the Dockerized transcriber demo got back to me with [this](https://codeberg.org/pluja/web-whisper/pulls/24#issuecomment-911363). Looks like there are plenty of alternatives, and even if none of the alternatives work, he also gave me instructions on how to fix myself.

## My Special Statistics

It looks like I speak at a rate of about 4000 words per 20 minutes. So that'd be about 12,000 words per hour. Looks like TED Talks have an [average spoken WPM of 173](https://virtualspeech.com/blog/average-speaking-rate-words-per-minute). Apparently based off the 20 minute sample I took, my average WPM is 200. Tony Robins' TED Talk's WPM was 201, for comparison.

## Paid API's

[Whisper](https://openai.com/pricing) is $0.006 (about half a cent) per minute. Seems pretty cheap! So one hour of talking would cost 36 cents to transcribe.