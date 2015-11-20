=head1 NAME

Perl Deparse plugin for L<Devel::Trepan> via L<B::DeparseTree>

=head1 SUMMARY

This adds I<deparse> and I<deval> commands to the L<Devel::Trepan>
debugger; I<deparse> deparses Perl code; I<deval> evaluates deparsed
perl at the current point.

=head1 DESCRIPTION

=head2 deparse

Deparses Perl from interpreter OPs. See L<C<deparse>|Devel::Trepan::CmdProcessor::Command::Deparse> for more information and command syntax.

=head2 deval

This is somewhat like
L<C<eval>|Devel::Trepan::CmdProcessor::Command::Eval> C<eval?> which
evaluates the Perl code that is about to be run, but (when it works),
it can be more reliable. Eval works on simple-minded string
manipulation to pull out what to evaluate, whereas C<deval> gets its
information directly from the interpreter code.

See L<C<deval>|Devel::Trepan::CmdProcessor::Command::Deval> for more information and command syntax.

=head1 AUTHORS

Rocky Bernstein

=head1 COPYRIGHT

Copyright (C) 2015 Rocky Bernstein <rocky@cpan.org>

This program is distributed WITHOUT ANY WARRANTY, including but not
limited to the implied warranties of merchantability or fitness for a
particular purpose.

The program is free software. You may distribute it and/or modify it
under the terms of the GNU General Public License as published by the
Free Software Foundation (either version 2 or any later version) and
the Perl Artistic License as published by O'Reilly Media, Inc. Please
open the files named gpl-2.0.txt and Artistic for a copy of these
licenses.

=cut
