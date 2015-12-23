# TODOs
## General
* Test effectiveness of different testing methods on known/control improvements. E.g. guantlets vs new-old
* Tidy up project: files and file structure, todo list, stashes
* dist testing/tuning: each instance of 'tester/worker' only uses 1 core, simply run multiply copies on same machine to use multiple cores
* look over other structs that can be packed better
* maybe worth looking over arrays etc seeing if any can be easily removed to lower cache usage
* should SqNB be declared later in enum, so gets value 128?
* slightly change uci module structure. rather than uciLoop calling uciQuit, instead call uciQuit specifically in main loop. this way could (if desired) call uciLoop again after first run.
* search.c: searchInteriorRecog: instead of switch statement over mattype, instead use functors and can then just do if (functor!=NULL && functor())
* do we not simply play a move immediately if only one? (and not infinite or w/e). only reason not to is if pondering to obtain a (good) ponder move
* aspiration windows
* test if true internal iterative deepening is any better than recursive solution
* add something to assert search state is clean at start (given assumption of clearing post search for speed)
* "WeightFactor - Determines how we interpolate the score between middlegame and endgame values. A lower value will cause the endgame score to be considered more important for the same material combination." same position not mat combo?
* Add hashfull and cpuload output, will be useful for ensuring hash pressure testing, for example. how to compute hashfull?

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
