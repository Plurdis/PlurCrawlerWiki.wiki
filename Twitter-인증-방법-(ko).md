트위터는 인증하는 방식이 다음과 같습니다.

1. TwitterCredentials에 컨슈머 키와 컨슈머 시크릿을 입력합니다.
2. TwitterTokenizer의 GetURL 함수를 이용해 요청 URL을 가져옵니다.
3. URL을 웹 브라우저에서 실행시켜서 PIN 번호를 받아냅니다.
4. 받은 PIN 번호를 TwitterCredentials에 주입합니다.
5. TwitterTokenizer에서 CredentialsCretification 함수를 통해 인증 정보를 적용시킵니다.

```cs
// Console App
var credentials = new TwitterCredentials("Your Consumer Key", "Your Consumer Secret");
var tokenizer = new TwitterTokenizer();

string url = tokenizer.GetURL(credentials);

Process.Start(url);

Console.WriteLine("Input PIN");
string pin = Console.ReadLine();

credentials.InputPIN(pin);
tokenizer.CredentialsCretification(credentials);

```

해당 예시는 콘솔에서 사용하는 예시입니다.

윈폼이나 WPF에서 사용할때에는 url 인증을 자체 웹 브라우저에서 진행 할 수도 있습니다.
