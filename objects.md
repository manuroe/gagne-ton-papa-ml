The objects to detect are wooden pieces from the game [Gagne Ton Papa](https://www.gigamic-adds.com/game/gagne-ton-papa). They have geometric shapes similar to Tetris pieces. Each piece has a uniform color.

The pieces are specified in [Rust](https://github.com/manuroe/gagne-ton-papa/blob/964dbb54d3b5024f43eaa858c4c4781cc8baf7eb/lib/src/game_data.rs#L26-L95) as follows:


```Rust
pub struct Piece {
    pub matrix: DMatrix<u32>,
    pub color: u32
}

pub enum PieceName {
    RedSquare1,
    TanBar2,
    BrownL3,
    OrangeBar3,
    PinkBar4,
    GreenL4,
    BlueT4,
    YellowZigZag4,
    VioletSquare4,
    OrangeL5,
    BrownT5,
    VioletZigZag5,
    BlueL5,
    PinkNotSquare5,
    YellowU5,
    BlueS5
}

impl PieceName {
    pub fn piece(&self) -> Piece {
        match *self {
            Self::RedSquare1 => Piece { 
                matrix: DMatrix::from_row_slice(1, 1, &[1]),
                color: 0xDA00022
            },
            Self::TanBar2 => Piece { 
                matrix: DMatrix::from_row_slice(2, 1, &[1, 1]),
                color: 0xF1955A
            },
            Self::BrownL3 => Piece { 
                matrix: DMatrix::from_row_slice(2, 2, &[1, 0, 1, 1]),
                color: 0x571C11
            },
            Self::OrangeBar3 => Piece { 
                matrix: DMatrix::from_row_slice(3, 1, &[1, 1, 1]),
                color: 0xEB700F
            },
            Self::PinkBar4 => Piece { 
                matrix: DMatrix::from_row_slice(4, 1, &[1, 1, 1, 1]),
                color: 0xE16BA4
            },
            Self::GreenL4 => Piece { 
                matrix: DMatrix::from_row_slice(3, 2, &[1, 0, 1, 0, 1, 1]),
                color: 0x8DC69E
            },
            Self::BlueT4 => Piece { 
                matrix: DMatrix::from_row_slice(3, 2, &[1, 0, 1, 1, 1, 0]),
                color: 0x36B0EA
            },
            Self::YellowZigZag4 => Piece { 
                matrix: DMatrix::from_row_slice(3, 2, &[0, 1, 1, 1, 1, 0]),
                color: 0xFEDA3C
            },
            Self::VioletSquare4 => Piece { 
                matrix: DMatrix::from_row_slice(2, 2, &[1, 1, 1, 1]),
                color: 0xA36FAD
            },
            Self::OrangeL5 => Piece { 
                matrix: DMatrix::from_row_slice(4, 2,  &[1, 0, 1, 0, 1, 0, 1, 1]),
                color: 0xEB700F
            },
            Self::BrownT5 => Piece { 
                matrix: DMatrix::from_row_slice(4, 2,  &[0, 1, 1, 1, 0, 1, 0, 1]),
                color: 0x571C11
            },
            Self::VioletZigZag5 => Piece { 
                matrix: DMatrix::from_row_slice(4, 2,  &[0, 1, 0, 1, 1, 1, 1, 0]),
                color: 0xA36FAD
            },
            Self::BlueL5 => Piece { 
                matrix: DMatrix::from_row_slice(3, 3,  &[1, 0, 0, 1, 0, 0, 1, 1, 1]),
                color: 0x063679
            },
            Self::PinkNotSquare5 => Piece { 
                matrix: DMatrix::from_row_slice(3, 2,  &[0, 1, 1, 1, 1, 1]),
                color: 0xE16BA4
            },
            Self::YellowU5 => Piece { 
                matrix: DMatrix::from_row_slice(3, 2,  &[1, 1, 1, 0, 1, 1]),
                color: 0xFEDA3C
            },
            Self::BlueS5 => Piece {  
                matrix: DMatrix::from_row_slice(3, 3,  &[0, 1, 1, 0, 1, 0, 1, 1, 0]),
                color: 0x36B0EA
            },
        }
    }
}
```
