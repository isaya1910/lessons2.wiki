У меня на проекте был примерно такой код:


const (
	MONTH TimePeriod = iota
	WEEK
	QUARTER
)

func (repository SalesManagerRepository) getSalesManagerStatistic(period TimePeriod) SaleSumByType {
	var data SaleSumByType
	switch period {
	case MONTH:
		data = repository.getMonthStatistic()
	case WEEK:
		data = repository.getWeekStatistic()
	case QUARTER:
		data = repository.getQuerterStatstic()
	}
	return data

}

Он выполнял простую вещь: в зависимости от типа периода брал данные с базы и возвращал агрегированные данные пользователя, похожие функции были и для филиалов и для департаментов. 


Потом я сформировал логический дизайн. 

1. Мне необходимо получать статистику пользователя, филиала либо департамента.

2. Мне поступает период по которому нужно посчитать эту статистику. Он может быть недельным или по месячным. 



type Period interface {
	ConvertToTime() (time.Time, time.Time) // здесь я конвертирую свой период в даты from to для работы с базой  
}

Создал две структуры MonthPeriod и WeekPeriod которые имплементируют интерфейс Period

type MonthPeriod struct {
	MonthNumber int
	Year        int
}

func (m *MonthPeriod) ConvertToTime() (time.Time, time.Time) {
	from := time.Date(m.Year, time.Month(m.MonthNumber), 1, 0, 0, 0, 0, time.UTC)
	to := from.AddDate(0, 1, -1)
	return from, to
}

type WeekPeriod struct {
	WeekNumber int
	Year       int
}

func (w *WeekPeriod) getMondayDate() time.Time {
	januaryFirst := time.Date(w.Year, 1, 1, 0, 0, 0, 0, time.UTC)
	_, januaryFirstWeek := januaryFirst.ISOWeek()

	if januaryFirstWeek > 1 {
		// January 1st is in the previous year's last ISO week
		januaryFirst = time.Date(w.Year, 1, 4, 0, 0, 0, 0, time.UTC)
	}

	daysToAdd := (w.WeekNumber-1)*7 - int(januaryFirst.Weekday()-time.Monday)
	mondayDate := januaryFirst.AddDate(0, 0, daysToAdd)
	return mondayDate
}

Дальше я создал интерфейс Statistic который является общим и для менеджеров и филиалов и других сущностей в будущем


type Statistic interface {
	Calculate() SaleSumByType
}

Теперь создаю структуру которая будет имплементировать интерфейс Статистика внутри этой структуры уже имеется интерфейс Period

type SalesManagerStatistic struct {
	p    Period
	sm   manager.SalesManager
	repo repository.SalesManagerRepository
}

И вот у меня получается чистая api функция без всяких  if else которую можно формировать декларативно
func getStatistic(statistic Statistic) SaleSumByType {
	return statistic.Calculate()
}

