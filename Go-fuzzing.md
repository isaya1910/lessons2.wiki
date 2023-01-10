У меня есть небольшой микросервис на Go примерно на 1500 строк кода.
Первая сложность которая возникла это то что go fuzzing работает только с 18 версии го, пришлось поднимать версию с 16.
Дальше была проблема в том что GoLand(ide) не хотел запускать эти тесты, пришлось гуглить и смотреть как запускать их с командной строки.
Но самая большая сложность была понять, как в целом писать fuzz тесты, потому что привык что в обычных unit test-ах есть given, result и expected. В fuzz тестирование как такого нет expected, потому что given берутся рандомные. Тут мне помог ChatGPT.
Еще также заметил что когда запустил тест довольно серьезно нагрелся мой мак.
Данный тест не выявил ошибку в моей функции (она довольно примитивная)

func FuzzCalculatePerformance(f *testing.F) {
	f.Fuzz(func(t *testing.T, targetValue int, currentValue int) {
		result := MakeCalculations(targetValue, currentValue)
		fmt.Println(targetValue, "-", currentValue)
		if result != NotEnough && currentValue <= 0 {
			t.Errorf("Expected NotEnough but got %v with targetValue %v and currentValue %v", result, targetValue, currentValue)
			return
		}
		if result != Good && targetValue <= currentValue {
			t.Errorf("Expected Good but got %v with targetValue %v and currentValue %v", result, targetValue, currentValue)
			return
		}
		if result != Normal && targetValue > currentValue && currentValue > 0 {
			return
		}
	})
}
