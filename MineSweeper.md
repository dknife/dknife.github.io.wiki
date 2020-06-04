``` java
package minesweep;
//////////////////////////////////////////////////
// 동명대학교 게임공학과
// 객체지향 프로그래밍 실습
import javax.swing.*;
import javax.swing.border.*;
import javax.swing.event.*;
import java.awt.*;
import java.awt.event.*;
import java.util.*;

public class minesweep extends JFrame {
	
	private int row = 30;
	private int col = 50;
	private int nBombs = 250;
	int imgSize = 30;
	
	private int cells[][];	
	private CellLabel cellLabels[][];	
	private boolean cellQueued[][];
	private Queue<Integer> indexQueue = new LinkedList<Integer>();
	
	Container scene[] = new Container[2];	
	ImageIcon icons[] = new ImageIcon[12];
	BevelBorder border=new BevelBorder(BevelBorder.RAISED);
	
	enum State{COVERED, OPEN, FLAGGED};
	
	class CellLabel extends JLabel {
		int r, c;
		State state = State.COVERED; // 0: covered , 1: open, 2: flagged
		
		CellLabel(ImageIcon icon, int r, int c) {
			super(icon);
			this.r = r; this.c = c;
			addMouseListener(new MouseAdapter() {
				minesweep frame = minesweep.this;
				public void mousePressed(MouseEvent e) {
					minesweep frame = minesweep.this;
					CellLabel thisLabel = (CellLabel) e.getSource();
					int btn = e.getButton();
					if(btn==1 && thisLabel.state== State.COVERED) frame.openCell(thisLabel.r, thisLabel.c);
					if(btn==1 && thisLabel.state == State.OPEN) frame.openNeighbor(thisLabel.r, thisLabel.c);	
					if(btn!=1 && thisLabel.state == State.COVERED) thisLabel.state = State.FLAGGED;
					else if(btn!=1 && thisLabel.state == State.FLAGGED) thisLabel.state = State.COVERED;
					thisLabel.changeLabel();
					frame.checkSuccess();
				}				
			});
		}
		public void changeLabel() {
			if(cellLabels[r][c].state == State.COVERED) cellLabels[r][c].setIcon(icons[10]); // covered
			if(cellLabels[r][c].state == State.OPEN && cells[r][c]>=0) cellLabels[r][c].setIcon(icons[cells[r][c]]);
			if(cellLabels[r][c].state == State.OPEN && cells[r][c]<0) cellLabels[r][c].setIcon(icons[9]);
			if(cellLabels[r][c].state == State.FLAGGED) cellLabels[r][c].setIcon(icons[11]); // flagged
		}
	}
	
	minesweep() {
		setTitle("Mine Sweeper (shamelessly) plagiarized by Young-Min ");		
		setSize(1024, 768);
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		scene[0] = new Container();
		scene[0].add(new JLabel(new ImageIcon("./image/logo.jpg")));
		setContentPane(scene[0]);
		scene[0].setLayout(new FlowLayout());
		addMouseListener(new MouseAdapter() { public void mouseClicked(MouseEvent e) { EnterGame(); } });		
		setVisible(true);		
		InputDialog dialog = new InputDialog(this, "You Win", true);
		dialog.setVisible(true);
	}	
	
	void EnterGame() {
		cells = new int[row][col];	
		cellLabels = new CellLabel[row][col];	
		cellQueued = new boolean[row][col];
		
		setSize(imgSize*col + 15, imgSize*row + 40);		
		scene[1] = new Container();
		scene[1].setLayout(null);
		setContentPane(scene[1]);
		prepareIcons();
		prepareLabels();
		prepareBoard();		
	}
	
	void checkSuccess() {
		for(int r=0;r<row;r++) 
			for(int c=0;c<col;c++) 
				if ( cells[r][c] == -1 && cellLabels[r][c].state != State.FLAGGED) return;			
				
		MyDialog dialog = new MyDialog(minesweep.this, "You Win", true);
		dialog.setVisible(true);
	}
	
	void addQueue(int r, int c) {		
		if( outOfBounds(r, c) ) return;
		if(cellQueued[r][c]) return;
		if(cellLabels[r][c].state != State.COVERED) return;
		if(cells[r][c] == -1) return;
		indexQueue.add(r); indexQueue.add(c);
		cellQueued[r][c] = true;
	}	
	
	void unmarkQueuedFlag() {
		for(int r=0;r<row;r++) 
			for(int c=0;c<col;c++) 
				cellQueued[r][c] = false;		
	}
	
	boolean outOfBounds(int r, int c) {
		return (r<0 || r>=row || c<0 || c>=col);
	}
	
	public void openCell(int r0, int c0) {
		if( outOfBounds(r0, c0) ) return;
		if(cellLabels[r0][c0].state == State.FLAGGED) return;
		if(cells[r0][c0] == -1) {
			cellLabels[r0][c0].state = State.OPEN;
			cellLabels[r0][c0].changeLabel();	
			MyDialog dialog = new MyDialog(minesweep.this, "OOOOPS! Game Over", true);
			dialog.setVisible(true);
			return; // Game Over
		}
		
		unmarkQueuedFlag();
		indexQueue.add(r0); indexQueue.add(c0);
		while(!indexQueue.isEmpty()) {
			int r = indexQueue.poll();
			int c = indexQueue.poll();			
			if(cellLabels[r][c].state == State.COVERED) {
				cellLabels[r][c].state = State.OPEN;
				cellLabels[r][c].changeLabel();								
			}			
			addQueue(r-1, c); if(cells[r][c]==0) addQueue(r, c-1);
			addQueue(r,c+1);  if(cells[r][c]==0) addQueue(r+1,c);			
		}
	}	
	
	public int flagged(int r, int c) {
		if( outOfBounds(r, c) ) return 0;
		return (cellLabels[r][c].state == State.FLAGGED)? 1: 0;
	}
	
	public void openNeighbor(int r, int c) {
		int nFlagged = 0;
		if ( cells[r][c] > 0 ) {
			nFlagged = flagged(r-1, c-1) + flagged(r-1, c) + flagged(r-1, c+1) + flagged(r, c-1) + 
					flagged(r, c+1) + flagged(r+1, c-1) + flagged(r+1, c) + flagged(r+1, c+1);			
			if(cells[r][c] == nFlagged) {
				openCell(r-1, c-1); openCell(r-1, c);	openCell(r-1, c+1);
				openCell(r, c-1);	openCell(r, c+1);
				openCell(r+1, c+1);	openCell(r+1, c-1);	openCell(r+1, c);
			}
		}
	}	
	
	void prepareIcons() {
		for(int i=0; i<=8; i++) icons[i] = new ImageIcon("./image/" + i + ".jpg"); // icons for 0 ~ 8
		icons[9] = new ImageIcon("./image/bomb.jpg");
		icons[10] = new ImageIcon("./image/covered.jpg");
		icons[11] = new ImageIcon("./image/flagged.jpg");
	}	
	
	void prepareLabels() {
		for(int r=0; r<row; r++) {
			for(int c=0; c<col; c++) {
				cells[r][c] = 0;
				cellLabels[r][c] = new CellLabel(icons[10], r, c); // <---------------- init cellLabels
				cellLabels[r][c].setBounds(c*imgSize, r*imgSize, imgSize, imgSize);
				cellLabels[r][c].setBorder(border);
				scene[1].add(cellLabels[r][c]);
			}
		}
	}	
	
	void clearCells() {
		for(int r=0; r<row; r++) {
			for(int c=0; c<col; c++) {
				cells[r][c] = 0;
				cellLabels[r][c].setIcon(icons[10]); // <---------------- cover cell
				cellLabels[r][c].state = State.COVERED;
			}
		}
	}	
	
	void initBombs() {
		for(int i=0; i<nBombs; i++) {
			int r, c;
			do {
				r = ((int)(row * Math.random())) % row;
				c = ((int)(col * Math.random())) % col;
			} while ( cells[r][c] == -1 );
			cells[r][c] = -1;	
		}
	}	
	
	int check(int r, int c) {
		if( outOfBounds(r, c) ) return 0;
		return (cells[r][c] == -1)? 1: 0;
	}	
	
	int checkAdjacentBombs(int r, int c) {
		return  check(r-1,c-1) + check(r-1,c) + check(r-1,c+1) + 
				check(r,c-1) + check(r,c+1) +
				check(r+1,c-1) + check(r+1,c) + check(r+1,c+1) ;
	}
	
	void computeNumAdjacentBomb() {
		for(int r=0; r<row; r++) {
			for(int c=0; c<col; c++) {
				if(cells[r][c] != -1) cells[r][c] = checkAdjacentBombs(r,c);
			}
		}
	}
	
	void prepareBoard() {
		clearCells();
		initBombs();
		computeNumAdjacentBomb();	
	}
		
	public static void main(String argv[]) {
		new minesweep();
	}
	
	////// Message Dialog ( Game Over or You Win message )
	class MyDialog extends JDialog {
		public MyDialog(JFrame frame, String title, boolean modal) {
			super(frame, title, modal);
			setLayout(new FlowLayout());
			setBounds(frame.getX()+ 150, frame.getY()+150, 500,100);
			JButton button = new JButton(title);
			add(button);
			button.addActionListener(new ActionListener() {
				public void actionPerformed(ActionEvent e) {
					minesweep.this.prepareBoard();
					minesweep.this.setVisible(true);
					dispose();					
				}				
			});
		}		
	}
	
	////// Game Customization Dialog
	class InputDialog extends JDialog {
		JSlider slider[] = new JSlider[3];
		JLabel v1;
		JLabel v2;
		JLabel v3;
		minesweep mainClass = minesweep.this;
		
		public InputDialog(JFrame frame, String title, boolean modal) {
			super(frame, title, modal);
			setLayout(null);
			setBounds(frame.getX()+ 150, frame.getY()+150, 500,500);
			
			slider[0] = new JSlider(JSlider.HORIZONTAL, 5, 30, mainClass.row);
			slider[1] = new JSlider(JSlider.HORIZONTAL, 5, 200, mainClass.col);
			slider[2] = new JSlider(JSlider.HORIZONTAL, 5, 1500, mainClass.nBombs);
			slider[0].setBounds(50, 50, 400, 50); slider[0].setPaintTicks(true);
			slider[1].setBounds(50, 150, 400, 50); slider[1].setPaintTicks(true);
			slider[2].setBounds(50, 250, 400, 50); slider[2].setPaintTicks(true);
			JLabel l1 = new JLabel("Row"); l1.setBounds(50, 0, 200, 50);
			JLabel l2 = new JLabel("Column"); l2.setBounds(50, 100, 200, 50);
			JLabel l3 = new JLabel("Number of Bombs"); l3.setBounds(50, 200, 200, 50);			
			add(l1); add(l2); add(l3);
			v1 = new JLabel(Integer.toString(slider[0].getValue())); v1.setBounds(50, 20, 200, 50);
			v2 = new JLabel(Integer.toString(slider[1].getValue())); v2.setBounds(50, 120, 200, 50);
			v3 = new JLabel(Integer.toString(slider[2].getValue())); v3.setBounds(50, 220, 200, 50);
			add(v1); add(v2); add(v3);
			add(slider[0]);
			add(slider[1]);
			add(slider[2]);
			SliderListener slider_listener = new SliderListener();
			slider[0].addChangeListener(slider_listener);
			slider[1].addChangeListener(slider_listener);
			slider[2].addChangeListener(slider_listener);
			JButton button = new JButton("OK! Let's Play!");
			button.setBounds(50, 300, 400, 100);
			add(button);
			button.addActionListener(new ActionListener() {
				public void actionPerformed(ActionEvent e) {
					dispose();					
				}				
			});
		}
		
		class SliderListener implements ChangeListener {
			public void stateChanged(ChangeEvent e) {
				mainClass.row = slider[0].getValue();
				mainClass.col = slider[1].getValue();
				mainClass.nBombs = slider[2].getValue();
				v1.setText(Integer.toString(slider[0].getValue())); 
				v2.setText(Integer.toString(slider[1].getValue()));
				v3.setText(Integer.toString(slider[2].getValue()));
			}
		}
		
	}
}
```