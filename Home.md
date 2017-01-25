
package currency;

import java.util.Scanner;

public class Currency {

	public static void main(String[] args) {

		Scanner scan = new Scanner(System.in);
		double cash = Double.parseDouble(scan.nextLine());
		String currency = scan.nextLine().toUpperCase();
		String change = scan.nextLine().toUpperCase();
		scan.close();
		
		double valueCurrency = change(cash, currency, change);
		System.out.printf("%.2f %s", valueCurrency, change);
		
	}

	private static double change(double cash, String currency, String change) {
		
		double toUsd = 1.79549;
        double toEur = 1.95583;
        double toGbp = 2.53405;
        
        switch (currency) {
        case "BGN": break; 
        case "USD": cash = cash * toUsd; break;
        case "EUR": cash = cash * toEur; break;
        case "GBP": cash = cash * toGbp; break;
        }
        switch (change) {
        case "BGN": break;
        case "USD": cash = cash / toUsd; break;
        case "EUR": cash = cash / toEur; break;
        case "GBP": cash = cash / toGbp; break;
        }
        	
		return cash;
	}
}