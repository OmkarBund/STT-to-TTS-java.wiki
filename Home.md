Welcome to the STT-to-TTS-java wiki!



//MAIN CODE

//Text to Speech lib files
import java.util.Locale;
import javax.speech.Central;
import javax.speech.synthesis.Synthesizer;
import javax.speech.synthesis.SynthesizerModeDesc;
//Speech to Text lib files
import edu.cmu.sphinx.frontend.util.Microphone;
import edu.cmu.sphinx.recognizer.Recognizer;
import edu.cmu.sphinx.result.Result;
import edu.cmu.sphinx.util.props.ConfigurationManager;
import edu.cmu.sphinx.util.props.PropertyException;
import java.io.File;
import java.io.IOException;
import java.net.URL;
import javax.speech.recognition.ResultToken;
public class TSStoSTT 
{
	public String speechtoText(URL url)
	{
		String nullValue = "";
		String resultText = "";
		try 
		{
			System.out.println("Loading...SpeechtoText");
			ConfigurationManager cm = new ConfigurationManager(url);
			Recognizer recognizer = (Recognizer) cm.lookup("recognizer");
			Microphone microphone = (Microphone) cm.lookup("microphone");
			recognizer.allocate();
			if (microphone.startRecording())
			{
				while (true)
				{
					System.out.println("Start speaking. Press Ctrl-C to quit.\n");
					Result result = recognizer.recognize();
					if (result != null)
					{
						System.out.println("Enter your choise"+ "\n");
						resultText = result.getBestFinalResultNoFiller();
						System.out.println("You said: " + resultText + "\n");
						return resultText;
					}
					else
					{
						System.out.println("I can't hear what you said.\n");
					}
				}
			}
			else
			{
				System.out.println("Cannot start microphone.");
				recognizer.deallocate();
				System.exit(1);
			}
		}
		/*
		catch (PropertyException e) 
		{
			System.err.println("Problem configuring HelloWorld: " + e);
			e.printStackTrace();
			return nullValue;
		}
		*/
		catch (Exception e) 
		{
			System.err.println("Problem in HelloWorld: " + e);
			e.printStackTrace();
			return nullValue;
		}
		return nullValue;
	}
	public void texttoSpeech(String str)
	{
		try
		{
			System.out.println("Loading...TexttoSpeech");
			System.setProperty("freetts.voices","com.sun.speech.freetts.en.us.cmu_us_kal.KevinVoiceDirectory");
			Central.registerEngineCentral("com.sun.speech.freetts.jsapi.FreeTTSEngineCentral");
			Synthesizer  synthesizer = Central.createSynthesizer(new SynthesizerModeDesc(Locale.US));
			synthesizer.allocate();
			synthesizer.resume();
			synthesizer.speakPlainText(str, null);
			synthesizer.waitEngineState(Synthesizer.QUEUE_EMPTY);
			synthesizer.deallocate();
		}
		/*
		catch(EngineException e)
		{
			System.err.println("Problem in HelloWorld: " + e);
			e.printStackTrace();
		}
		catch(InterruptedException e)
		{
			System.err.println("Problem in HelloWorld: " + e);
			e.printStackTrace();
		}
		catch(AudioException e)
		{
			System.err.println("Problem in HelloWorld: " + e);
			e.printStackTrace();
		}
		*/
		catch(Exception e)
		{
			System.err.println("Problem in HelloWorld: " + e);
			e.printStackTrace();
		}
	}
	public static void main(String[] args)
	{
		TSStoSTT tss = new TSStoSTT();
		URL url;
		String stt = "";
		try
		{
		if (args.length > 0) 
		{
		url = new File(args[0]).toURI().toURL();
		stt = tss.speechtoText(url);
		} 
		else 
		{
		url = TSStoSTT.class.getResource("helloworld.config.xml");
		stt = tss.speechtoText(url);
		}
		}
		/*
		catch(MalformedURLException e)
		{
			System.err.println("Problem in HelloWorld: " + e);
			e.printStackTrace();
		}
		*/
		catch(Exception e)
		{
			System.err.println("Problem in HelloWorld: " + e);
			e.printStackTrace();
		}
		tss.texttoSpeech(stt);
			System.out.println("LOADING COMPLETED...");
	}
}










lib file requires the following libraries:

1. FreeTTS(TTS_LIB)
	- cmu_time_awb.jar
	- cmu_us_kal.jar
	- cmudict04.jar
	- cmulex.jar
	- cmultimelex.jar
	- en_us.jar
	- freetts.jar
	- freetts-jsapi10.jar
	- jsapi.jar
	- mbrola.jar
2. Sphinx4(STT_LIB)
	- cgjsapi.jar
	- jsapi.jar
	- sphinx4.jar
	- WSJ_8gau_13dCep_16k_40mel_130Hz_6800Hz.jar