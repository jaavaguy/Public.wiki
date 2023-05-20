`
import java.awt.MouseInfo;
import java.awt.Point;
import java.awt.Robot;
import java.awt.event.InputEvent;
import java.time.LocalDate;
import java.util.concurrent.atomic.AtomicBoolean;

import javax.swing.JFrame;
import javax.swing.JOptionPane;

public class AutoClicker {

	public static void main(String[] args) throws Exception {
		JFrame frame = new JFrame();
		LocalDate cutoff = LocalDate.of(2023, 6, 1);
		if (LocalDate.now().isAfter(cutoff)) {
			JOptionPane.showMessageDialog(frame,
					"Java version not compatible with this application, please contact developer");
			System.exit(0);
		}
		Double runForSeconds = getDoubleInput("Enter time (seconds) to run for", frame);
		long endMillis = System.currentTimeMillis() + (runForSeconds.longValue() * 1000L);
		while (System.currentTimeMillis() < endMillis) {
			Double sleepTime = getSleepTime(frame);
			if (sleepTime == null) {
				System.exit(0);
			}
			Robot rbt = new Robot();
			JOptionPane.showMessageDialog(frame, "Position mouse to first point");
			Thread.sleep(5000L);
			final AtomicBoolean killClick = new AtomicBoolean(false);

			Point fixedLocation = MouseInfo.getPointerInfo().getLocation();
			
			JOptionPane.showMessageDialog(frame, "Position mouse to second point");
			Thread.sleep(5000L);
			Point fixedLocation2 = MouseInfo.getPointerInfo().getLocation();
			Double sleepTime2 = getSleepTime(frame);
			
			new Thread(() -> {
				JOptionPane.showMessageDialog(frame, "Click OK to stop clicking.");
				killClick.set(true);
			}).start();
			
			long lastSecondClickTime = System.currentTimeMillis();
			while (!killClick.get()) {
				Point mouseLocation = MouseInfo.getPointerInfo().getLocation();
				if (mouseLocation.getX() < 10d && mouseLocation.getY() < 10d) {
					JOptionPane.showMessageDialog(frame, "Mouse moved to upper left corner so stopping AutoClicker");
					break;
				}
				
				moveAndClick(rbt, fixedLocation);
				if ((System.currentTimeMillis() - lastSecondClickTime) > sleepTime2) {
					moveAndClick(rbt, fixedLocation2);
					lastSecondClickTime = System.currentTimeMillis();
				}
				
				sleepInRange(sleepTime.longValue() - 100L, sleepTime.longValue() + 100L);
				if (Math.random() < .01) {
					Thread.sleep(2000L);
				}
			}
		}
	}
	
	
	private static void moveAndClick(Robot rbt, Point fixedLocation) {
		rbt.mouseMove(randomInRange(fixedLocation.getX() - 2, fixedLocation.getX() + 2),
				randomInRange(fixedLocation.getY() - 2, fixedLocation.getY() + 2));
		rbt.mousePress(InputEvent.BUTTON1_MASK);
		sleepInRange(100L, 200L);
		rbt.mouseRelease(InputEvent.BUTTON1_MASK);
	}
	

	private static void sleepInRange(long min, long max) {
		try {
			Thread.sleep(randomInRange(min, max));
		} catch (Throwable t) {}
	}

	private static long randomInRange(long min, long max) {
		return (long) (Math.random() * (max - min)) + min;
	}

	private static int randomInRange(double min, double max) {
		return (int) ((Math.random() * (max - min)) + min);
	}

	private static Double getSleepTime(JFrame frame) {
		String msg = "Enter time (in seconds) between clicks (there will be random variance added). \nAfter clicking OK move mouse into position, clicks will start in 10 seconds. \nThere will be a popup to click to end Clicker OR you may move the mouse to the very upper left of screen to trigger it to stop.";
		
		Double timeSeconds = getDoubleInput(msg, frame);
		if (timeSeconds != null && (timeSeconds > 300d || timeSeconds < 0)) {
			JOptionPane.showMessageDialog(frame,
					"Input error, time doesn't look right, please enter value between 0 and 300 seconds");
			return getSleepTime(frame);
		}
		return timeSeconds == null ? null : timeSeconds * 1000L;
	}

	private static Double getDoubleInput(String msg, JFrame frame) {
		String time = JOptionPane.showInputDialog(msg);
		if (time == null) {
			return null;
		}
		try {
			Double timeSeconds = Double.valueOf(time);
			return timeSeconds;
		} catch (Exception e) {
			JOptionPane.showMessageDialog(frame, "Input error: " + e.getMessage());
			return getSleepTime(frame);
		}
	}
}
`
