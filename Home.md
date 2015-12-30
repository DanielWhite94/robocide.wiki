# TODOs
## General
* Focus on reducing overheads when searching (i.e. check whole path from receiving 'go' command to printing the result). Will help in super fast games.
* timer_create() and related functions might be worth looking into. Can get a signal/callback when timer expires, might be easier than testing
each node. If not timer_create stuff try clock_gettime, probably with CLOCK_MONOTONIC_RAW.
* Think about setting node->bound if mate distance pruning does not cutoff (but still improves alpha or beta).
* Give a bonus for kings having castling rights? Think of as a form of mobility.
* So called 'elephantis' effect, where e.g. 7 knights beat 3 queens, even though naive material counts would suggest otherwise 7N=22.75, 3Q=30.00.
* Supporting gaviota tables wouldn't be too hard - could probably stick them in easywin range (+eval to help progress). Nalmov also easy, can just map directly to mates/draws. Trick is when to use which tables, leaves, pv, root etc.
* Allow tuning check extension from uci (and any other search options we've missed).
* Think about fractional plies - would allow finer tuning of extensions/reductions. Needs thought as to how will be stored in TT.
* Consider adding pawn to 7th/promotion extension.
* Specialised popcount routines for certain numbers of bits or certain patterns, e.g:
    * only a single file/rank set - popcountrank() and popcountfile(). Something like popcountrank(set, r) { return popcount8(set>>(8*r)); }.
    * popcountn(), where n=8,16,32,64 is the maximum number of bits which can be ever be set.
* Use builtins such as popcount and bitscan.
* Safe mobility - only count squares which are safe, e.g. don't count places where a knight would be attacked by an opp pawn. This might help to detect trapped pieces, especially if use a non-linear scale (so difference between 0 and 1 or 2 safe squares is much larger than the difference between say 8 and 9 safe squares).
* could extract search interior recognisers into own file.
* Test effectiveness of different testing methods on known/control improvements. E.g. gauntlets vs new-old
* Tidy up project: files and file structure, todo list, stashes
* dist testing/tuning: each instance of 'tester/worker' only uses 1 core, simply run multiple copies on same machine to use multiple cores
* look over other structs that can be packed better
* maybe worth looking over arrays etc seeing if any can be easily removed to lower cache usage
* slightly change uci module structure. rather than uciLoop calling uciQuit, instead call uciQuit specifically in main loop. this way could (if desired) call uciLoop again after first run.
* search.c: searchInteriorRecog: instead of switch statement over mattype, instead use functors and can then just do if (functor!=NULL && functor())
* do we not simply play a move immediately if only one? (and not infinite or w/e). only reason not to is if pondering to obtain a (good) ponder move
* aspiration windows
* test if true internal iterative deepening is any better than recursive solution
* add something to assert search state is clean at start (given assumption of clearing post search for speed)
* "WeightFactor - Determines how we interpolate the score between middlegame and endgame values. A lower value will cause the endgame score to be considered more important for the same material combination." same position not mat combo?
* Add hashfull and cpuload output, will be useful for ensuring hash pressure testing, for example. how to compute hashfull?
* aligned malloc for e.g. htable_t
* interior recog could have unit tests which compare against tablebase for correctness. can simply loop over ALL positions (e.g. KPvK only at most 64*63*62*2 positions)
* SEE for qsearch to either order or prune captures
* attract kings to passed pawns - or square infront perhaps (good to block opponent pawn, and also good to lead own pawn to promotion)
* mirroring and flipping to test eval
* connnected rook eval
* method of presorting moves might not be good - could try instead just picking best move each time
* could use git commit hooks to reduce work needed
    * pre commit could test debug version for errors and also node count on a benchmark (like stockfish does)
    * post commit could add to list of engines and begin testing
* lmr reductions
* delta pruning
* better passed pawn evaluation: things like major behind, blocked, unstoppable etc
* king and pawn endgame mattype (special case not including kpvk). Could handle things like things like pawn races.
* special eval case for KPvKP - can use knowledge we have from KPvK bitbase like how stockfish does?
* collect stats about most common piece configurations in endgames (over many games and opponents). Can then focus on improving eval for most common.
* gcc vector extensions - for eval can keep mg/eg pair in one of these
* typedef struct { Score min, max; } Window, which things such as nodes would use.
    * windowClip(Window *window, Score score, Bound bound) function - which would tighten a bound if possible. Would be used as:
        * if (isdeaddrawrecog()) windowClip(window, ScoreDraw, BoundExact);
        * if (isblockedrecog()) windowClip(window, ScoreDraw, BoundLower);
    * bool windowCutoff(window) -
    * Score windowGetScore(Window *window)
    * Bound windowGetBound(Window *window)
	* void windowInf(Window *window) - makes a window with bound type none and +-inf for alpha/beta
    * void windowNegate(Window *window) - for passing to other side to move in the search

## History Heuristic
try only updating if cutoff? (i.e. score>=beta, not just for any best move)

also both fruit and stockfish seem to decrement history entries for quiet moves
which were not the best

stockfish does the following:
```
// Quiet best move: update history
    if (    bestValue >= beta
        && !pos.capture_or_promotion(bestMove)
        && !inCheck)
    {
        // Increase history value of the cut-off move and decrease all the other
        // played non-capture moves.
        Value bonus = Value(int(depth) * int(depth));
        History.update(pos.moved_piece(bestMove), to_sq(bestMove), bonus);
        for (int i = 0; i < quietCount - 1; ++i)
        {
            Move m = quietsSearched[i];
            History.update(pos.moved_piece(m), to_sq(m), -bonus);
        }
    }
```

# Debugging in Cutechess
allows asserts to be shown: dup2(fileno(stdout), fileno(stderr));

# Chess960 Support
* UCI option: UCI_Chess960 (boolean)
* Castling:
    * Sent in the form king "takes" own rook (e.g. e1h1 for the white short castle move in the normal chess start position).
    * Castling rights are specified with the letter of the castle rook's line, upper case letters for white and lower case letters for black. E.g. standard position would be: rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w AHah - 0 1.
    * Also should probably internally store castling moves as king takes rook. Move needs updating to reflect this and also anything which uses it (such as generating and making moves). Also want to make sure this doesn't get confused with a genuine capture (e.g. in qsearch).
    * Rules:
        * After a-side castling, the king finishes on the c-file (c1 for White, c8 for Black) and the a-side rook finishes on the d-file (d1 for White, d8 for Black).
        * After h-side castling, the king finishes the g-file and the h-side rook finishes on the f-file
        * The king and the castling rook must not have previously moved, including having castled.
        * No square between the king's initial and final squares (and including them) may be under attack by an enemy piece.
        * All squares between the king's initial and final squares (including the final square), and all squares between the rook's initial and final squares (including the final square), must be vacant except for the king and castling rook.
    * Will need to change how we update castling rights and isxstmincheck() will require testing a different bitboard span.
* Input/output with gui (e.g. movetostr and strtomove) needs changing. These depend on whether UCI_Chess960 is true or false.

