Welcome to the karani wiki!
import React, { useState, useEffect, useCallback } from 'react';
import { initializeApp } from 'firebase/app';
import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged, signOut } from 'firebase/auth';
import {
  getFirestore,
  doc,
  getDoc,
  addDoc,
  setDoc,
  updateDoc,
  deleteDoc,
  onSnapshot,
  collection,
  query,
  where,
  getDocs,
  serverTimestamp,
  arrayUnion,
  arrayRemove
} from 'firebase/firestore';

// Global variables provided by the Canvas environment
const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
const firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : {};
const initialAuthToken = typeof __initial_auth_token !== 'undefined' ? __initial_auth_token : null;

// Helper to convert base64 to ArrayBuffer for audio (if needed for TTS, not used in this app)
function base64ToArrayBuffer(base64) {
  const binaryString = window.atob(base64);
  const len = binaryString.length;
  const bytes = new Uint8Array(len);
  for (let i = 0; i < len; i++) {
    bytes[i] = binaryString.charCodeAt(i);
  }
  return bytes.buffer;
}

// Helper to convert PCM to WAV (if needed for TTS, not used in this app)
function pcmToWav(pcmData, sampleRate) {
  const numChannels = 1;
  const bytesPerSample = 2; // 16-bit PCM
  const wavHeader = new ArrayBuffer(44);
  const view = new DataView(wavHeader);

  // RIFF identifier
  writeString(view, 0, 'RIFF');
  // File size (placeholder)
  view.setUint32(4, 36 + pcmData.byteLength, true);
  // WAVE identifier
  writeString(view, 8, 'WAVE');
  // FMT sub-chunk
  writeString(view, 12, 'fmt ');
  // FMT sub-chunk size
  view.setUint32(16, 16, true);
  // Audio format (1 for PCM)
  view.setUint16(20, 1, true);
  // Number of channels
  view.setUint16(22, numChannels, true);
  // Sample rate
  view.setUint32(24, sampleRate, true);
  // Byte rate (SampleRate * NumChannels * BytesPerSample)
  view.setUint32(28, sampleRate * numChannels * bytesPerSample, true);
  // Block align (NumChannels * BytesPerSample)
  view.setUint16(32, numChannels * bytesPerSample, true);
  // Bits per sample
  view.setUint16(34, bytesPerSample * 8, true);
  // Data sub-chunk
  writeString(view, 36, 'data');
  // Data size (placeholder)
  view.setUint32(40, pcmData.byteLength, true);

  const blob = new Blob([wavHeader, pcmData], { type: 'audio/wav' });
  return blob;
}

function writeString(view, offset, s) {
  for (let i = 0; i < s.length; i++) {
    view.setUint8(offset + i, s.charCodeAt(i));
  }
}

// Exponential backoff utility for API calls
async function exponentialBackoffFetch(url, options, retries = 5, delay = 1000) {
  for (let i = 0; i < retries; i++) {
    try {
      const response = await fetch(url, options);
      if (!response.ok) {
        if (response.status === 429 && i < retries - 1) { // Too Many Requests
          await new Promise(res => setTimeout(res, delay));
          delay *= 2; // Exponential increase
          continue;
        }
        throw new Error(`HTTP error! status: ${response.status}`);
      }
      return response;
    } catch (error) {
      console.error(`Fetch attempt ${i + 1} failed:`, error);
      if (i < retries - 1) {
        await new Promise(res => setTimeout(res, delay));
        delay *= 2;
      } else {
        throw error;
      }
    }
  }
}


// Main App Component
const App = () => {
  const [db, setDb] = useState(null);
  const [auth, setAuth] = useState(null);
  const [userId, setUserId] = useState(null);
  const [userDisplayName, setUserDisplayName] = useState('');
  const [isAuthReady, setIsAuthReady] = useState(false);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  const [view, setView] = useState('home'); // 'home', 'createTournament', 'joinTournament', 'tournamentDashboard', 'tournamentDetails', 'updateMatch'
  const [tournaments, setTournaments] = useState([]);
  const [myTournaments, setMyTournaments] = useState([]);
  const [selectedTournament, setSelectedTournament] = useState(null);
  const [tournamentName, setTournamentName] = useState('');
  const [tournamentCode, setTournamentCode] = useState('');

  const [matchDetails, setMatchDetails] = useState(null); // For current match viewing/updating
  const [player1Score, setPlayer1Score] = useState(0);
  const [player2Score, setPlayer2Score] = useState(0);

  // New states for Gemini API integration
  const [tournamentInsight, setTournamentInsight] = useState('');
  const [generatingInsight, setGeneratingInsight] = useState(false);

  // Initialize Firebase
  useEffect(() => {
    try {
      const app = initializeApp(firebaseConfig);
      const firestore = getFirestore(app);
      const firebaseAuth = getAuth(app);
      setDb(firestore);
      setAuth(firebaseAuth);

      const unsubscribe = onAuthStateChanged(firebaseAuth, async (user) => {
        if (user) {
          setUserId(user.uid);
          setUserDisplayName(user.displayName || `User_${user.uid.substring(0, 6)}`);
          setIsAuthReady(true);
        } else {
          // Sign in anonymously if no initial token or user is not authenticated
          try {
            if (initialAuthToken) {
              await signInWithCustomToken(firebaseAuth, initialAuthToken);
            } else {
              await signInAnonymously(firebaseAuth);
            }
          } catch (e) {
            console.error("Error during anonymous sign-in or custom token sign-in:", e);
            setError("Failed to authenticate. Please try again.");
          }
        }
        setLoading(false);
      });

      return () => unsubscribe();
    } catch (e) {
      console.error("Error initializing Firebase:", e);
      setError("Failed to initialize the app. Check Firebase config.");
      setLoading(false);
    }
  }, []);

  // Fetch all tournaments and user-specific tournaments
  useEffect(() => {
    if (!db || !isAuthReady || !userId) return;

    // Listen for all public tournaments
    const publicTournamentsCollectionRef = collection(db, `artifacts/${appId}/public/data/dls_tournaments`);
    const unsubscribePublic = onSnapshot(publicTournamentsCollectionRef, (snapshot) => {
      const fetchedTournaments = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
      setTournaments(fetchedTournaments);
    }, (e) => {
      console.error("Error fetching public tournaments:", e);
      setError("Failed to load public tournaments.");
    });

    // Listen for tournaments the current user is part of (as admin or participant)
    const userTournamentsCollectionRef = collection(db, `artifacts/${appId}/public/data/dls_tournaments`);
    const q1 = query(userTournamentsCollectionRef, where("adminUserId", "==", userId));
    const q2 = query(userTournamentsCollectionRef, where("participants", "array-contains", userId));

    const unsubscribeMyTournaments1 = onSnapshot(q1, (snapshot) => {
      const adminTournaments = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
      setMyTournaments(prev => {
        const combined = [...prev, ...adminTournaments];
        return Array.from(new Set(combined.map(t => t.id)))
                    .map(id => combined.find(t => t.id === id));
      });
    }, (e) => {
      console.error("Error fetching user's admin tournaments:", e);
    });

    const unsubscribeMyTournaments2 = onSnapshot(q2, (snapshot) => {
      const joinedTournaments = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
      setMyTournaments(prev => {
        const combined = [...prev, ...joinedTournaments];
        return Array.from(new Set(combined.map(t => t.id)))
                    .map(id => combined.find(t => t.id === id));
      });
    }, (e) => {
      console.error("Error fetching user's joined tournaments:", e);
    });

    return () => {
      unsubscribePublic();
      unsubscribeMyTournaments1();
      unsubscribeMyTournaments2();
    };
  }, [db, isAuthReady, userId]);

  // Handle tournament dashboard view and real-time match updates
  useEffect(() => {
    if (!db || !selectedTournament) return;

    // Reset insight when selected tournament changes
    setTournamentInsight('');

    const matchesCollectionRef = collection(db, `artifacts/${appId}/public/data/dls_tournaments/${selectedTournament.id}/matches`);
    const unsubscribeMatches = onSnapshot(matchesCollectionRef, (snapshot) => {
      const fetchedMatches = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
      setSelectedTournament(prev => ({ ...prev, matches: fetchedMatches }));
    }, (e) => {
      console.error("Error fetching matches:", e);
      setError("Failed to load matches for the tournament.");
    });

    return () => unsubscribeMatches();
  }, [db, selectedTournament]);

  const handleCreateTournament = async () => {
    if (!db || !userId || !tournamentName.trim()) {
      setError("Tournament name is required.");
      return;
    }
    setLoading(true);
    setError(null);
    try {
      // Create a unique code for the tournament (e.g., first 6 chars of doc ID)
      const newTournamentRef = collection(db, `artifacts/${appId}/public/data/dls_tournaments`);
      const docRef = await addDoc(newTournamentRef, {
        name: tournamentName.trim(),
        adminUserId: userId,
        participants: [userId], // Admin is automatically a participant
        status: 'open',
        createdAt: serverTimestamp(),
        matches: []
      });
      const generatedCode = docRef.id.substring(0, 6).toUpperCase();
      await updateDoc(docRef, { code: generatedCode });

      setTournamentName('');
      setView('tournamentDashboard');
      setSelectedTournament({ id: docRef.id, name: tournamentName.trim(), adminUserId: userId, participants: [userId], status: 'open', code: generatedCode, matches: [] });
      alertUser("Tournament created successfully! Code: " + generatedCode);
    } catch (e) {
      console.error("Error creating tournament:", e);
      setError("Failed to create tournament. Please try again.");
    } finally {
      setLoading(false);
    }
  };

  const handleJoinTournament = async () => {
    if (!db || !userId || !tournamentCode.trim()) {
      setError("Tournament code is required.");
      return;
    }
    setLoading(true);
    setError(null);
    try {
      const q = query(collection(db, `artifacts/${appId}/public/data/dls_tournaments`), where("code", "==", tournamentCode.trim().toUpperCase()));
      const querySnapshot = await getDocs(q);

      if (querySnapshot.empty) {
        setError("Tournament not found. Please check the code.");
        setLoading(false);
        return;
      }

      const tournamentDoc = querySnapshot.docs[0];
      const tournamentData = tournamentDoc.data();
      const tournamentId = tournamentDoc.id;

      if (tournamentData.participants.includes(userId)) {
        alertUser("You are already a participant in this tournament.");
        setTournamentCode('');
        setView('tournamentDashboard');
        setSelectedTournament({ id: tournamentId, ...tournamentData });
        setLoading(false);
        return;
      }

      await updateDoc(doc(db, `artifacts/${appId}/public/data/dls_tournaments`, tournamentId), {
        participants: arrayUnion(userId)
      });

      setTournamentCode('');
      setView('tournamentDashboard');
      setSelectedTournament({ id: tournamentId, ...tournamentData, participants: [...tournamentData.participants, userId] });
      alertUser("Joined tournament successfully!");
    } catch (e) {
      console.error("Error joining tournament:", e);
      setError("Failed to join tournament. Please try again.");
    } finally {
      setLoading(false);
    }
  };

  const handleStartMatch = async (p1Id, p2Id) => {
    if (!db || !selectedTournament || !userId) return;
    setLoading(true);
    setError(null);

    // Prevent a user from starting a match against themselves or if a match already exists
    const existingMatch = selectedTournament.matches?.find(
      m => (m.player1Id === p1Id && m.player2Id === p2Id) || (m.player1Id === p2Id && m.player2Id === p1Id)
    );
    if (existingMatch) {
      alertUser("A match between these players already exists or is in progress.");
      setLoading(false);
      return;
    }

    try {
      const matchCollectionRef = collection(db, `artifacts/${appId}/public/data/dls_tournaments/${selectedTournament.id}/matches`);
      const newMatchRef = await addDoc(matchCollectionRef, {
        tournamentId: selectedTournament.id,
        player1Id: p1Id,
        player2Id: p2Id,
        player1Score: 0,
        player2Score: 0,
        status: 'ongoing', // or 'pending', 'finished'
        createdAt: serverTimestamp()
      });
      alertUser("Match started! You can now update scores.");
      setLoading(false);
      // Directly go to match update view for this match
      setMatchDetails({
        id: newMatchRef.id,
        tournamentId: selectedTournament.id,
        player1Id: p1Id,
        player2Id: p2Id,
        player1Score: 0,
        player2Score: 0,
        status: 'ongoing'
      });
      setPlayer1Score(0);
      setPlayer2Score(0);
      setView('updateMatch');
    } catch (e) {
      console.error("Error starting match:", e);
      setError("Failed to start match. Please try again.");
    } finally {
      setLoading(false);
    }
  };

  const handleUpdateScore = async () => {
    if (!db || !matchDetails || !userId) return;
    setLoading(true);
    setError(null);

    // Only allow participating players to update the score
    if (userId !== matchDetails.player1Id && userId !== matchDetails.player2Id) {
      setError("You are not authorized to update this match score.");
      setLoading(false);
      return;
    }

    try {
      const matchDocRef = doc(db, `artifacts/${appId}/public/data/dls_tournaments/${matchDetails.tournamentId}/matches`, matchDetails.id);
      await updateDoc(matchDocRef, {
        player1Score: parseInt(player1Score),
        player2Score: parseInt(player2Score)
      });
      alertUser("Score updated!");
    } catch (e) {
      console.error("Error updating score:", e);
      setError("Failed to update score. Please try again.");
    } finally {
      setLoading(false);
    }
  };

  const handleFinishMatch = async () => {
    if (!db || !matchDetails || !userId) return;
    setLoading(true);
    setError(null);

    // Only allow participating players to finish the match
    if (userId !== matchDetails.player1Id && userId !== matchDetails.player2Id) {
      setError("You are not authorized to finish this match.");
      setLoading(false);
      return;
    }

    try {
      const matchDocRef = doc(db, `artifacts/${appId}/public/data/dls_tournaments/${matchDetails.tournamentId}/matches`, matchDetails.id);
      await updateDoc(matchDocRef, {
        status: 'finished',
        finishedAt: serverTimestamp()
      });
      alertUser("Match finished!");
      setView('tournamentDashboard'); // Go back to dashboard after finishing
      setMatchDetails(null);
    } catch (e) {
      console.error("Error finishing match:", e);
      setError("Failed to finish match. Please try again.");
    } finally {
      setLoading(false);
    }
  };

  // Utility to show messages to the user instead of alert()
  const alertUser = (message) => {
    // Implement a custom modal or message box here
    // For now, we'll use a simple state to display messages
    setError(message); // Re-using error state for general messages too
    setTimeout(() => setError(null), 5000); // Clear message after 5 seconds
  };

  const getLeaderboard = useCallback((tournament) => {
    if (!tournament || !tournament.matches || !tournament.participants) return [];

    const playerStats = {};
    tournament.participants.forEach(pId => {
      playerStats[pId] = {
        score: 0,
        wins: 0,
        losses: 0,
        draws: 0,
        matchesPlayed: 0,
        id: pId,
        displayName: (pId === userId) ? userDisplayName : `User_${pId.substring(0, 6)}` // Use actual display name for current user
      };
    });

    tournament.matches.forEach(match => {
      if (match.status === 'finished') {
        const p1 = playerStats[match.player1Id];
        const p2 = playerStats[match.player2Id];

        if (p1 && p2) {
          p1.matchesPlayed++;
          p2.matchesPlayed++;

          if (match.player1Score > match.player2Score) {
            p1.wins++;
            p2.losses++;
            p1.score += 3; // 3 points for a win
          } else if (match.player2Score > match.player1Score) {
            p2.wins++;
            p1.losses++;
            p2.score += 3;
          } else {
            p1.draws++;
            p2.draws++;
            p1.score += 1; // 1 point for a draw
            p2.score += 1;
          }
        }
      }
    });

    return Object.values(playerStats).sort((a, b) => b.score - a.score);
  }, [userId, userDisplayName]); // Added dependencies for useCallback

  const handleGenerateTournamentInsight = async () => {
    if (!selectedTournament || !db) return;

    setGeneratingInsight(true);
    setTournamentInsight('');
    setError(null);

    try {
      const leaderboard = getLeaderboard(selectedTournament);
      const finishedMatches = selectedTournament.matches?.filter(m => m.status === 'finished') || [];

      let matchResultsSummary = "No matches have been completed yet.";
      if (finishedMatches.length > 0) {
        matchResultsSummary = finishedMatches.map(match => {
          const p1Name = match.player1Id === userId ? `${userDisplayName} (You)` : `User_${match.player1Id.substring(0, 6)}`;
          const p2Name = match.player2Id === userId ? `${userDisplayName} (You)` : `User_${match.player2Id.substring(0, 6)}`;
          return `${p1Name} (${match.player1Score}) vs ${p2Name} (${match.player2Score})`;
        }).join('\n');
      }

      let participantList = selectedTournament.participants?.map(pId => {
        return pId === userId ? `${userDisplayName} (You)` : `User_${pId.substring(0, 6)}`;
      }).join(', ') || 'No participants yet.';

      let leaderboardSummary = "Leaderboard is empty.";
      if (leaderboard.length > 0) {
        leaderboardSummary = leaderboard.map((player, index) =>
          `${index + 1}. ${player.displayName}: ${player.score} points (${player.wins}W-${player.losses}L-${player.draws}D)`
        ).join('\n');
      }

      const prompt = `You are a DLS Tournament commentator and analyst. Based on the following tournament data, provide a concise and engaging summary, highlighting key matches, standout player performances, and current standings analysis. Also, offer a brief, insightful prediction for potential future outcomes or challenges in the tournament.

Tournament Name: ${selectedTournament.name}
Status: ${selectedTournament.status}
Participants: ${participantList}

---
Completed Match Results:
${matchResultsSummary}
---
Current Leaderboard:
${leaderboardSummary}
---

Please provide your commentary and analysis:`;

      const chatHistory = [{ role: "user", parts: [{ text: prompt }] }];
      const payload = { contents: chatHistory };
      const apiKey = ""; // Keep this empty, runtime will provide it
      const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-05-20:generateContent?key=${apiKey}`;

      const response = await exponentialBackoffFetch(apiUrl, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(payload)
      });

      const result = await response.json();

      if (result.candidates && result.candidates.length > 0 &&
          result.candidates[0].content && result.candidates[0].content.parts &&
          result.candidates[0].content.parts.length > 0) {
        const text = result.candidates[0].content.parts[0].text;
        setTournamentInsight(text);
      } else {
        setError("Failed to generate insight: No content received.");
        console.error("Gemini API response missing content:", result);
      }
    } catch (e) {
      console.error("Error generating tournament insight:", e);
      setError("Failed to generate tournament insight. Please try again later.");
    } finally {
      setGeneratingInsight(false);
    }
  };

  const signOutUser = async () => {
    if (auth) {
      try {
        await signOut(auth);
        setUserId(null);
        setUserDisplayName('');
        setIsAuthReady(false);
        setView('home'); // Go back to home after signing out
        alertUser("Signed out successfully!");
      } catch (e) {
        console.error("Error signing out:", e);
        setError("Failed to sign out.");
      }
    }
  };

  if (loading && !isAuthReady) {
    return (
      <div className="flex items-center justify-center min-h-screen bg-gray-900 text-white">
        <div className="text-xl font-semibold">Loading App...</div>
      </div>
    );
  }

  return (
    <div className="min-h-screen bg-gradient-to-br from-gray-900 to-black text-white p-4 font-inter">
      <style>{`
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap');
        body { font-family: 'Inter', sans-serif; }
      `}</style>
      <header className="flex flex-col sm:flex-row justify-between items-center py-4 px-6 bg-gray-800 rounded-lg shadow-lg mb-6">
        <h1 className="text-3xl font-bold text-green-400 mb-2 sm:mb-0">DLS Tournament Tracker</h1>
        {userId && isAuthReady && (
          <div className="flex items-center space-x-4">
            <span className="text-md font-medium text-gray-300">Logged in as: {userDisplayName} (ID: {userId})</span>
            <button
              onClick={signOutUser}
              className="px-4 py-2 bg-red-600 hover:bg-red-700 text-white font-semibold rounded-md shadow-md transition duration-300 ease-in-out transform hover:scale-105"
            >
              Sign Out
            </button>
          </div>
        )}
      </header>

      {error && (
        <div className="bg-red-500 p-3 rounded-md mb-4 text-center font-semibold animate-pulse">
          {error}
        </div>
      )}

      {loading && isAuthReady && (
        <div className="text-center text-green-400 mb-4">Processing...</div>
      )}

      {view === 'home' && (
        <div className="flex flex-col items-center justify-center space-y-6 mt-10">
          <h2 className="text-2xl font-semibold text-gray-200">Welcome to DLS Tournaments!</h2>
          <p className="text-gray-400 text-center max-w-lg">
            Create new tournaments, join your friends' games, and track scores in real-time.
          </p>
          <div className="flex flex-col sm:flex-row space-y-4 sm:space-y-0 sm:space-x-4">
            <button
              onClick={() => setView('createTournament')}
              className="px-6 py-3 bg-blue-600 hover:bg-blue-700 text-white font-bold rounded-lg shadow-xl transition duration-300 ease-in-out transform hover:scale-105"
            >
              Create New Tournament
            </button>
            <button
              onClick={() => setView('joinTournament')}
              className="px-6 py-3 bg-green-600 hover:bg-green-700 text-white font-bold rounded-lg shadow-xl transition duration-300 ease-in-out transform hover:scale-105"
            >
              Join Existing Tournament
            </button>
          </div>
          <button
            onClick={() => setView('tournamentDashboard')}
            className="mt-6 px-6 py-3 bg-purple-600 hover:bg-purple-700 text-white font-bold rounded-lg shadow-xl transition duration-300 ease-in-out transform hover:scale-105"
          >
            View My Tournaments
          </button>
        </div>
      )}

      {view === 'createTournament' && (
        <div className="max-w-md mx-auto bg-gray-800 p-8 rounded-xl shadow-2xl space-y-6">
          <h2 className="text-2xl font-bold text-center text-green-400">Create New Tournament</h2>
          <input
            type="text"
            placeholder="Tournament Name"
            value={tournamentName}
            onChange={(e) => setTournamentName(e.target.value)}
            className="w-full p-3 rounded-md bg-gray-700 border border-gray-600 text-white focus:outline-none focus:ring-2 focus:ring-green-500"
          />
          <div className="flex justify-end space-x-4">
            <button
              onClick={() => setView('home')}
              className="px-5 py-2 bg-gray-600 hover:bg-gray-700 text-white font-semibold rounded-md shadow-md transition duration-300 ease-in-out transform hover:scale-105"
            >
              Cancel
            </button>
            <button
              onClick={handleCreateTournament}
              className="px-5 py-2 bg-blue-600 hover:bg-blue-700 text-white font-semibold rounded-md shadow-md transition duration-300 ease-in-out transform hover:scale-105"
              disabled={loading}
            >
              {loading ? 'Creating...' : 'Create Tournament'}
            </button>
          </div>
        </div>
      )}

      {view === 'joinTournament' && (
        <div className="max-w-md mx-auto bg-gray-800 p-8 rounded-xl shadow-2xl space-y-6">
          <h2 className="text-2xl font-bold text-center text-green-400">Join Tournament</h2>
          <input
            type="text"
            placeholder="Tournament Code (e.g., ABCDEF)"
            value={tournamentCode}
            onChange={(e) => setTournamentCode(e.target.value)}
            className="w-full p-3 rounded-md bg-gray-700 border border-gray-600 text-white focus:outline-none focus:ring-2 focus:ring-green-500"
          />
          <div className="flex justify-end space-x-4">
            <button
              onClick={() => setView('home')}
              className="px-5 py-2 bg-gray-600 hover:bg-gray-700 text-white font-semibold rounded-md shadow-md transition duration-300 ease-in-out transform hover:scale-105"
            >
              Cancel
            </button>
            <button
              onClick={handleJoinTournament}
              className="px-5 py-2 bg-green-600 hover:bg-green-700 text-white font-semibold rounded-md shadow-md transition duration-300 ease-in-out transform hover:scale-105"
              disabled={loading}
            >
              {loading ? 'Joining...' : 'Join Tournament'}
            </button>
          </div>
        </div>
      )}

      {view === 'tournamentDashboard' && (
        <div className="max-w-4xl mx-auto bg-gray-800 p-8 rounded-xl shadow-2xl space-y-8">
          <h2 className="text-3xl font-bold text-center text-green-400">Your Tournaments</h2>
          {myTournaments.length === 0 ? (
            <p className="text-center text-gray-400">You haven't created or joined any tournaments yet.</p>
          ) : (
            <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
              {myTournaments.map(tournament => (
                <div
                  key={tournament.id}
                  className="bg-gray-700 p-6 rounded-lg shadow-lg border border-gray-600 hover:border-green-500 transition duration-300 cursor-pointer"
                  onClick={() => {
                    setSelectedTournament(tournament);
                    setView('tournamentDetails');
                  }}
                >
                  <h3 className="text-xl font-semibold text-white mb-2">{tournament.name}</h3>
                  <p className="text-gray-400">Code: <span className="font-mono text-green-300">{tournament.code}</span></p>
                  <p className="text-gray-400">Participants: {tournament.participants?.length || 0}</p>
                  <p className="text-gray-400">Status: <span className="capitalize">{tournament.status}</span></p>
                </div>
              ))}
            </div>
          )}
          <div className="flex justify-center mt-6 space-x-4">
            <button
              onClick={() => setView('home')}
              className="px-6 py-3 bg-gray-600 hover:bg-gray-700 text-white font-bold rounded-lg shadow-xl transition duration-300 ease-in-out transform hover:scale-105"
            >
              Back to Home
            </button>
            <button
              onClick={() => setView('createTournament')}
              className="px-6 py-3 bg-blue-600 hover:bg-blue-700 text-white font-bold rounded-lg shadow-xl transition duration-300 ease-in-out transform hover:scale-105"
            >
              Create New
            </button>
            <button
              onClick={() => setView('joinTournament')}
              className="px-6 py-3 bg-green-600 hover:bg-green-700 text-white font-bold rounded-lg shadow-xl transition duration-300 ease-in-out transform hover:scale-105"
            >
              Join New
            </button>
          </div>
        </div>
      )}

      {view === 'tournamentDetails' && selectedTournament && (
        <div className="max-w-5xl mx-auto bg-gray-800 p-8 rounded-xl shadow-2xl space-y-8">
          <h2 className="text-3xl font-bold text-center text-green-400">{selectedTournament.name}</h2>
          <p className="text-center text-gray-400">Code: <span className="font-mono text-green-300">{selectedTournament.code}</span></p>

          <div className="grid grid-cols-1 md:grid-cols-2 gap-8">
            {/* Participants List */}
            <div>
              <h3 className="text-2xl font-semibold text-white mb-4">Participants ({selectedTournament.participants?.length || 0})</h3>
              <ul className="bg-gray-700 p-4 rounded-lg shadow-inner space-y-2 max-h-60 overflow-y-auto">
                {selectedTournament.participants?.map(pId => (
                  <li key={pId} className="text-gray-300 flex justify-between items-center py-1 border-b border-gray-600 last:border-b-0">
                    <span>{pId === userId ? `${userDisplayName} (You)` : `User_${pId.substring(0, 6)}`}</span>
                    {pId !== userId && ( // Allow challenging others
                      <button
                        onClick={() => handleStartMatch(userId, pId)}
                        className="ml-2 px-3 py-1 bg-indigo-600 hover:bg-indigo-700 text-white text-sm rounded-md transition duration-300"
                        disabled={loading}
                      >
                        {loading ? 'Starting...' : 'Challenge'}
                      </button>
                    )}
                  </li>
                ))}
              </ul>
            </div>

            {/* Matches List */}
            <div>
              <h3 className="text-2xl font-semibold text-white mb-4">Matches ({selectedTournament.matches?.length || 0})</h3>
              {selectedTournament.matches?.length === 0 ? (
                <p className="text-gray-400">No matches started yet.</p>
              ) : (
                <ul className="bg-gray-700 p-4 rounded-lg shadow-inner space-y-2 max-h-60 overflow-y-auto">
                  {selectedTournament.matches
                    ?.sort((a, b) => (b.createdAt?.toDate() || 0) - (a.createdAt?.toDate() || 0)) // Sort by newest first
                    .map(match => (
                    <li key={match.id} className="text-gray-300 py-2 border-b border-gray-600 last:border-b-0">
                      <div className="flex justify-between items-center">
                        <span className="font-semibold text-white">
                          {match.player1Id === userId ? `${userDisplayName} (You)` : `User_${match.player1Id.substring(0, 6)}`} vs.
                          {match.player2Id === userId ? `${userDisplayName} (You)` : `User_${match.player2Id.substring(0, 6)}`}
                        </span>
                        <span className="text-sm text-gray-400 capitalize">({match.status})</span>
                      </div>
                      <div className="text-sm text-gray-300 mt-1">
                        Score: {match.player1Score} - {match.player2Score}
                      </div>
                      {(match.player1Id === userId || match.player2Id === userId) && match.status === 'ongoing' && (
                        <button
                          onClick={() => {
                            setMatchDetails(match);
                            setPlayer1Score(match.player1Score);
                            setPlayer2Score(match.player2Score);
                            setView('updateMatch');
                          }}
                          className="mt-2 px-3 py-1 bg-yellow-600 hover:bg-yellow-700 text-white text-sm rounded-md transition duration-300"
                        >
                          Update Score
                        </button>
                      )}
                    </li>
                  ))}
                </ul>
              )}
            </div>
          </div>

          {/* Leaderboard */}
          <div>
            <h3 className="text-2xl font-semibold text-white mb-4">Leaderboard</h3>
            {getLeaderboard(selectedTournament).length === 0 ? (
              <p className="text-gray-400">Play matches to see the leaderboard!</p>
            ) : (
              <table className="min-w-full bg-gray-700 rounded-lg shadow-md overflow-hidden">
                <thead>
                  <tr className="bg-gray-600">
                    <th className="py-2 px-4 text-left text-sm font-semibold text-gray-200">Rank</th>
                    <th className="py-2 px-4 text-left text-sm font-semibold text-gray-200">Player</th>
                    <th className="py-2 px-4 text-left text-sm font-semibold text-gray-200">Score</th>
                    <th className="py-2 px-4 text-left text-sm font-semibold text-gray-200">Wins</th>
                    <th className="py-2 px-4 text-left text-sm font-semibold text-gray-200">Losses</th>
                    <th className="py-2 px-4 text-left text-sm font-semibold text-gray-200">Draws</th>
                    <th className="py-2 px-4 text-left text-sm font-semibold text-gray-200">Matches</th>
                  </tr>
                </thead>
                <tbody>
                  {getLeaderboard(selectedTournament).map((player, index) => (
                    <tr key={player.id} className={`${index % 2 === 0 ? 'bg-gray-700' : 'bg-gray-650'} border-b border-gray-600 last:border-b-0`}>
                      <td className="py-2 px-4 text-gray-300">{index + 1}</td>
                      <td className="py-2 px-4 text-white font-medium">{player.id === userId ? `${userDisplayName} (You)` : `User_${player.id.substring(0, 6)}`}</td>
                      <td className="py-2 px-4 text-green-300 font-bold">{player.score}</td>
                      <td className="py-2 px-4 text-gray-300">{player.wins}</td>
                      <td className="py-2 px-4 text-gray-300">{player.losses}</td>
                      <td className="py-2 px-4 text-gray-300">{player.draws}</td>
                      <td className="py-2 px-4 text-gray-300">{player.matchesPlayed}</td>
                    </tr>
                  ))}
                </tbody>
              </table>
            )}
          </div>

          {/* Gemini Insight Feature */}
          <div className="flex flex-col items-center space-y-4">
            <button
              onClick={handleGenerateTournamentInsight}
              className="px-6 py-3 bg-pink-600 hover:bg-pink-700 text-white font-bold rounded-lg shadow-xl transition duration-300 ease-in-out transform hover:scale-105"
              disabled={generatingInsight}
            >
              {generatingInsight ? 'Generating Insight... ✨' : 'Generate Tournament Insight ✨'}
            </button>
            {generatingInsight && (
              <p className="text-gray-400">Please wait, AI is analyzing the tournament...</p>
            )}
            {tournamentInsight && (
              <div className="bg-gray-700 p-6 rounded-lg shadow-inner border border-gray-600 w-full">
                <h3 className="text-xl font-semibold text-white mb-2">Tournament Analysis:</h3>
                <p className="text-gray-300 whitespace-pre-wrap">{tournamentInsight}</p>
              </div>
            )}
          </div>

          <div className="flex justify-center mt-6 space-x-4">
            <button
              onClick={() => {
                setSelectedTournament(null);
                setView('tournamentDashboard');
              }}
              className="px-6 py-3 bg-gray-600 hover:bg-gray-700 text-white font-bold rounded-lg shadow-xl transition duration-300 ease-in-out transform hover:scale-105"
            >
              Back to My Tournaments
            </button>
          </div>
        </div>
      )}

      {view === 'updateMatch' && matchDetails && (
        <div className="max-w-md mx-auto bg-gray-800 p-8 rounded-xl shadow-2xl space-y-6">
          <h2 className="text-2xl font-bold text-center text-green-400">Update Match Score</h2>
          <p className="text-center text-gray-300">
            {matchDetails.player1Id === userId ? `${userDisplayName} (You)` : `User_${matchDetails.player1Id.substring(0, 6)}`} vs.
            {matchDetails.player2Id === userId ? `${userDisplayName} (You)` : `User_${matchDetails.player2Id.substring(0, 6)}`}
          </p>

          <div className="flex items-center space-x-4">
            <label htmlFor="player1Score" className="text-white font-semibold flex-1">
              {matchDetails.player1Id === userId ? `${userDisplayName} Score:` : `User_${matchDetails.player1Id.substring(0, 6)} Score:`}
            </label>
            <input
              id="player1Score"
              type="number"
              min="0"
              value={player1Score}
              onChange={(e) => setPlayer1Score(e.target.value)}
              className="w-24 p-2 rounded-md bg-gray-700 border border-gray-600 text-white focus:outline-none focus:ring-2 focus:ring-green-500 text-center"
            />
          </div>

          <div className="flex items-center space-x-4">
            <label htmlFor="player2Score" className="text-white font-semibold flex-1">
              {matchDetails.player2Id === userId ? `${userDisplayName} Score:` : `User_${matchDetails.player2Id.substring(0, 6)} Score:`}
            </label>
            <input
              id="player2Score"
              type="number"
              min="0"
              value={player2Score}
              onChange={(e) => setPlayer2Score(e.target.value)}
              className="w-24 p-2 rounded-md bg-gray-700 border border-gray-600 text-white focus:outline-none focus:ring-2 focus:ring-green-500 text-center"
            />
          </div>

          <div className="flex justify-end space-x-4 mt-6">
            <button
              onClick={() => {
                setMatchDetails(null);
                setView('tournamentDetails');
              }}
              className="px-5 py-2 bg-gray-600 hover:bg-gray-700 text-white font-semibold rounded-md shadow-md transition duration-300 ease-in-out transform hover:scale-105"
            >
              Cancel
            </button>
            <button
              onClick={handleUpdateScore}
              className="px-5 py-2 bg-blue-600 hover:bg-blue-700 text-white font-semibold rounded-md shadow-md transition duration-300 ease-in-out transform hover:scale-105"
              disabled={loading}
            >
              {loading ? 'Updating...' : 'Update Score'}
            </button>
            <button
              onClick={handleFinishMatch}
              className="px-5 py-2 bg-red-600 hover:bg-red-700 text-white font-semibold rounded-md shadow-md transition duration-300 ease-in-out transform hover:scale-105"
              disabled={loading}
            >
              {loading ? 'Finishing...' : 'Finish Match'}
            </button>
          </div>
        </div>
      )}
    </div>
  );
};

export default App;
