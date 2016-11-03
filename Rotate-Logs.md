Log::Log4perl::Tiny provides some flexibility through method [`fh`](https://metacpan.org/pod/Log::Log4perl::Tiny#fh2). This gives you most of the tools you need for log rotation, but it also makes it difficult to provide a generic "reopen" capability because the things you can set are quite generic (i.e. they might be something different from just plain files).

Assuming your log file path is in environment variable `LOG_FILEPATH`, one simple way to prepare for log rotation is with a tiny wrapper function like this:

    use Log::Log4perl::Tiny qw< build_channels >;
    sub reopen_logs {
        get_logger->fh(build_channels(file_append => $ENV{LOG_FILEPATH}));
    }

The imported function [`build_channels`](https://metacpan.org/pod/Log::Log4perl::Tiny#build_channels) takes care to open the file in the proper way (by the way, you might just as well choose to use `file_create` instead of `file_append`, although I find the latter a bit more on the safe side speaking of logs).

When you set a new filehandle like this, the old one goes out of scope and gets automatically closed, and the new one will be used from that point on.

With `reopen_logs` at your disposal, you can setup log file handling like this (assuming you want to bind to the `USR1` signal to reopen logs):

    reopen_logs(); # first initialization
    $SIG{USR1} = sub { reopen_logs() };

This is a nice start.

If you want your log re-opening to happen only at certain stages in your code (e.g. to avoid having related logs split into two different log files), you can of course use a flag variable:

    my $REOPEN_LOGS = 0;
    $SIG{USR1} = sub { $REOPEN_LOGS = 1 };

so that, when you are comfortable with log reopening, you can do this:

    if ($REOPEN_LOGS) {
        reopen_logs();
        $REOPEN_LOGS = 0;
    }

If you are using `logrotate`, this latter approach might mean that there can be some noticeable delay between the rotation event (and the reception of the `USR1` signal) and the actual reopening event. In this case, it's probably better to aim for option `delaycompress` if you want to compress the logs. This might also be useful if your system is heavily loaded.

A complete example illustrating the technique above can be helpful:

    #!/usr/bin/env perl
    use strict;
    use Log::Log4perl::Tiny qw< :easy build_channels >;
    
    Log::Log4perl->easy_init($INFO);
    
    $ENV{LOG_FILEPATH} //= 'test.log';
    $SIG{USR1} = sub { reopen_logs() };
    reopen_logs();
    
    while ('necessary') {
       INFO scalar localtime;
       sleep 1;
    }
    
    sub reopen_logs {
        get_logger->fh(build_channels(file_append => $ENV{LOG_FILEPATH}));
    }

This is a possible driver script for testing:

    #!/bin/bash
    
    # clean-up to avoid past executions residuals
    rm -f test.log*
    
    # launch the test program in background and take note of its PID
    ./prova.pl &
    pid="$!"

    # give the program time to produce some logs
    sleep 3

    # do the rotation...
    mv test.log test.log.1

    # ... then the typical "postrotate" command signalling the process
    kill -USR1 "$pid"

    # some more time to produce logs in the new file
    sleep 3

    # take the process down and let things settle a bit
    kill -TERM "$pid"
    sleep 1
    
    # print results. Note that "test.log" contains the latest log lines
    # with respect to "test.log.1" (which is "older")
    echo 'test.log--------'
    cat test.log
    echo '----------------'
    
    echo 'test.log.1------'
    cat test.log.1
    echo '----------------'
    
    # clean-up
    rm -f test.log*

An example outcome:

    test.log--------
    [2016/11/03 08:15:13] [ INFO] Thu Nov  3 08:15:13 2016
    [2016/11/03 08:15:14] [ INFO] Thu Nov  3 08:15:14 2016
    [2016/11/03 08:15:15] [ INFO] Thu Nov  3 08:15:15 2016
    ----------------
    test.log.1------
    [2016/11/03 08:15:10] [ INFO] Thu Nov  3 08:15:10 2016
    [2016/11/03 08:15:11] [ INFO] Thu Nov  3 08:15:11 2016
    [2016/11/03 08:15:12] [ INFO] Thu Nov  3 08:15:12 2016
    ----------------



### `close`r control

If you are not comfortable with the automatic handle closing behaviour, you might want to gain finer control via a sub reference. In this case, you set the `fh` once and for all, while keeping all the fun in the subroutine you pass as reference:

    get_logger->fh(\&emit_log);

    my $REOPEN_LOGS;
    $SIG{USR1} = sub { $REOPEN_LOGS = 1 };
    # ... or just set $REOPEN_LOGS to 1 whenever you need to do close-then-reopen
    {
        my $fh;
        sub close_log {
            close $fh or warn "close(): $!";
            $fh = undef;
            return;
        }
        sub open_log {
            open $fh, '>', $ENV{LOG_FILEPATH} or die "open(): $!";
        }
        sub emit_log {
            $REOPEN_LOGS = close_log() if $fh && $REOPEN_LOGS;
            open_log() unless $fh;
            print {$fh} $_[0];
        }
    }

One thing to notice in this case is that the closing/opening of the log happens lazily in this case, i.e. only when the first log for a file has to be written. This might lead to some surprises, e.g. log files not appearing or being closed very late (because the program might not be logging anything). Again, this situation is a good candidate for `logrotate`'s option `delaycompress` if you're planning to use it.
